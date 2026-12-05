# C library reference

The `exfat-resize` C11 library grows or shrinks an existing exFAT filesystem in place. It
accepts caller-provided block-device and allocation interfaces, has no operating
system dependency, and reports the recovery boundary reached by every call.
It is continuously tested with GCC and Clang on Linux, Apple Clang on macOS,
and MSVC on Windows.

Before integrating the library, read the operational [safety
requirements](CLI.md#safety), [filesystem compatibility
requirements](#filesystem-compatibility), and [transaction and
recovery guarantees](TRANSACTION.md). The library is not a filesystem checker,
partitioning library, journal, rollback mechanism, or repair facility. The
caller must provide exclusive access to the filesystem and a verified backup.

The public interface is declared in `<exfat_resize.h>`. Headers under `lib/`
are private implementation details.

## Filesystem compatibility

The filesystem must meet these prerequisites:

- Conform to exFAT revision 1.00 with a single FAT; TexFAT/two-FAT volumes are
  not supported.
- Be clean and not have the exFAT media-failure flag set.
- When accessed through a block device, have a filesystem sector size that is
  a multiple of the block device's sector size.
- Not contain Vendor Allocation directory entries, whose allocation semantics
  cannot be interpreted without recognizing their vendor GUID.
- For growth, gain enough clusters to hold the replacement allocation bitmap
  in the newly added tail space.
- For shrink, fit all current allocations, including the full current bitmap,
  below the new heap boundary. The bitmap is shortened only at final commit;
  exceptionally tight targets can therefore be rejected even when a smaller
  final bitmap would fit.
- For growth, not have a source cluster recorded as bad where the expanded FAT
  would overlap it. Bad clusters that remain in the Cluster Heap at the same
  physical location are preserved.

As a compatibility exception, an empty regular file may have `NoFatChain` set
when `FirstCluster`, `ValidDataLength`, and `DataLength` are all zero. macOS can
leave this flag set after truncating a file to zero bytes. If resizing rewrites
the file's entry set, it clears the flag and updates the checksum. Entry sets
that do not need rewriting are preserved.

## Calling `exfat_resize`

```c
enum exfat_resize_error exfat_resize(
    const struct exfat_resize_block_device *device,
    uint64_t target_size,
    const struct exfat_resize_allocator *allocator,
    const struct exfat_resize_monitor *monitor,
    enum exfat_resize_stage *stage);
```

`device`, `target_size`, and `allocator` are required. `monitor` and `stage`
may be null. The library validates the required argument objects before
performing I/O, allocating memory, or invoking a monitor callback.

The `device`, `allocator`, and any nonnull `monitor` objects, their callback
pointers, and context pointer values must remain valid and unchanged until the
call returns. Callback-owned state must remain valid, but callbacks may modify
it. The library retains none of these pointers after return. A nonnull `stage`
must remain writable until return.

`target_size` is the requested filesystem size in bytes. It is rounded down to
a whole filesystem sector. A larger rounded target requests growth; a smaller
one requests shrink. An equal rounded size is invalid. Targets must fit the device
view and satisfy geometry and compatibility requirements. Shrink retains the
heap offset and cluster size and requires space below the target boundary for
all current allocations, including the full existing bitmap. Otherwise it returns
`EXFAT_RESIZE_INSUFFICIENT_SHRINK_SPACE` before writing. The bitmap is trimmed at
final commit. The library does not resize backing storage or interpret partition
tables; callers must not reduce backing storage until shrink succeeds.

Sector zero in the supplied device view must be the main exFAT boot sector.
Callback sector numbers are zero-based within that view. The library does not
add the boot sector's `PartitionOffset` to callback addresses.

A minimal call using ordinary heap allocation is:

```c
#include <exfat_resize.h>

#include <stdlib.h>

static void *allocate(void *context, size_t size)
{
    (void)context;
    return malloc(size);
}

static void deallocate(void *context, void *memory, size_t size)
{
    (void)context;
    (void)size;
    free(memory);
}

struct exfat_resize_allocator allocator = {
    .allocate = allocate,
    .deallocate = deallocate
};
enum exfat_resize_stage stage;
enum exfat_resize_error error;

error = exfat_resize(&device, target_size, &allocator, NULL, &stage);
```

The example omits construction and exclusive ownership of `device`, which are
application-specific. Always interpret an error together with `stage` before
deciding how to recover.

## Block-device contract

`struct exfat_resize_block_device` describes a synchronous, sector-addressed
device:

- `sector_size` is a power of two from 512 through 4096 bytes;
- `sector_count` is nonzero;
- `read`, `write`, and `sync` are all required;
- `context` is passed unchanged to each callback.

The filesystem sector size is read from the exFAT boot sector and must be a
multiple of the device sector size. The library adapts filesystem-sector I/O
to the smaller callback sectors when necessary.

`read` and `write` are called only with a nonzero, in-range transfer. The
buffer contains at least `sector_count * sector_size` bytes, and the callback
must access only those bytes. A callback returns zero only after completing
the entire transfer; any nonzero result reports an I/O failure. A failed write
may already have modified some or all of its range. A successful write must be
visible to later reads through the same device view.

`sync` returns zero only after every preceding successful write is durable.
The library's recovery guarantees depend on the operating system and storage
device honoring that contract.

Callbacks are synchronous. Buffers are borrowed only for the callback and must
not be retained or accessed after it returns.

## Allocator contract

`struct exfat_resize_allocator` is a required resource provider with its own
context. Both `allocate` and `deallocate` are required; the library has no
default allocator.

`allocate` is called only with a nonzero size. It returns either null or at
least that many readable and writable bytes, aligned for `max_align_t`, with
the effective-type behavior of storage returned by C11 `malloc`. Every live
allocation must be disjoint from other live allocations, public argument
objects, and callback-owned state.

Every successful allocation is passed exactly once to `deallocate`, using its
original pointer and size, before `exfat_resize` returns. `deallocate` is never
called with a null pointer or zero size. A null allocation result produces
`EXFAT_RESIZE_OUT_OF_MEMORY`.

Working-memory sizes and lifetimes are documented under [Memory
requirements](TRANSACTION.md#memory-requirements). Applications may use heap
memory, memory-mapped temporary storage, or another implementation satisfying
the allocator contract.

## Operation monitor

`struct exfat_resize_monitor` is optional and has a context independent from
the allocator and device contexts. In a nonnull monitor,
`cancellation_requested` and `report_event` are independently optional.

Both callbacks run synchronously on the thread executing `exfat_resize`; the
library does not continue until the callback returns. They may be called
repeatedly and must not reenter the active resize. Callback execution time
directly delays the operation, so implementations should return promptly. They
are responsible for safely accessing any state shared with another thread,
signal handler, console-control handler, or event loop. A C++ exception must
not escape across the C interface.

### Cooperative cancellation

`cancellation_requested` returns zero to continue and nonzero to request
cancellation. When the library observes a nonzero result at a checkpoint, it
aborts the resize through the normal error path and returns
`EXFAT_RESIZE_CANCELLED`. The callback is not consulted again after that result
is observed, so it does not need to keep returning nonzero.

Cancellation is cooperative. It is observed only at safe transaction
boundaries and cannot preempt a block-device or allocator callback already in
progress. Cleanup and synchronization already required for an issued write are
allowed to finish. When a request is observed, `exfat_resize` returns
`EXFAT_RESIZE_CANCELLED` unless required cleanup fails, and `stage` describes
the applicable recovery path.

Invalid public arguments are rejected before the cancellation callback is
consulted. A concrete allocation, read, write, or synchronization failure is
not replaced by a cancellation request arising during that operation.
`COMPLETED` is terminal: after reporting it, `exfat_resize` returns success
without consulting the cancellation callback again.

During shrink compaction, cancellation completes any active publication,
synchronizes the current allocations, and clears/synchronizes the dirty flag.
`EXFAT_RESIZE_CANCELLED` with `EXFAT_RESIZE_STAGE_SOURCE_READY` means the filesystem is clean at its
original size, with completed moves retained. A retry starts a new validated
operation. Cleanup I/O failures take precedence and never report `SOURCE_READY`.
The last cancellation checkpoint precedes bitmap truncation; after it, the final
geometry commit and clean-state synchronization finish without further polling.

Cooperative cancellation does not protect against process termination, a
crash, power loss, `SIGKILL`, or `TerminateProcess`. If the caller does not
receive a recovery stage, follow the conservative abnormal-termination
procedure in [Recovery after failure](CLI.md#recovery-after-failure).

### Cancellation checkpoints and responsiveness

A cancellation checkpoint calls `cancellation_requested` once. A nonzero
result stops the operation before the next work unit, after any required cleanup.
An already-started work unit finishes, and a concrete failure from that unit takes precedence over a
concurrent cancellation request. Checkpoint counts are not part of the API.

Cancellation checkpoints are placed at transaction boundaries and between
bounded units of long, size-dependent library work. Their exact locations,
frequency, and work-unit sizes are implementation details and may change
between releases. No wall-clock response time is guaranteed: callbacks and
synchronization are synchronous, and work already started is allowed to
finish. The library does not check cancellation after `COMPLETED`.

### Structured events

`report_event` receives a borrowed `struct exfat_resize_event`. The pointer is
valid only during the callback. Reporting is observational: the callback has
no result and cannot replace the library result or directly alter control flow.
It may update caller-owned state that a later cancellation callback observes.

Every event contains:

- `level`: a generic filtering and presentation severity;
- `code`: a permanent semantic identifier;
- `values`: `EXFAT_RESIZE_EVENT_VALUE_COUNT` code-specific unsigned integers
  (currently three), with unused elements set to zero.

Event levels form the closed `enum exfat_resize_event_level`. Event codes use
an open `uint32_t` namespace so later 2.x releases can add codes without
changing the monitor structure. Callers must tolerate unknown event codes by
ignoring them or displaying their numeric level, code, and values. Published
codes are never renumbered or reused for different semantics.

The initial code is `EXFAT_RESIZE_EVENT_CODE_STAGE_ENTERED`. It is emitted at
`EXFAT_RESIZE_EVENT_LEVEL_INFO` after each stage becomes authoritative. A
successful call reports these stages once and in order:

1. `PREFLIGHT`
2. `PREPARING`
3. `RESIZING`
4. `FINALIZING`
5. `COMPLETED`

For this code, `values[0]` contains the newly entered stage. `values[1]` is
zero for the first four stages; at `COMPLETED`, it contains the exact resulting
filesystem size in bytes after filesystem-sector rounding. `values[2]` is
zero. Shrink cancellation may instead terminate at `SOURCE_READY`, whose
`values[1]` is the unchanged filesystem size in bytes. Existing stage numbers
retain their meanings; stage values are not an ordinal progress scale.
Calls rejected by the initial structural argument validation emit no
events. Target and filesystem validation that requires device I/O occurs
after `PREFLIGHT` is reported. A failure reports the stages reached before
return and may report a detailed diagnostic as described below. Successful
stage reporting and recovery boundaries are unchanged.

### Failure diagnostics

Allocation, FAT-chain, and directory validation report the first failing
check at `EXFAT_RESIZE_EVENT_LEVEL_ERROR`. The library stops at that failure;
it does not continue scanning to collect all problems. A covered check emits
one diagnostic where the cause is known, without repeating it as the error
propagates. Diagnostics add no allocation, device access, or cancellation
polling. A cancellation request made from the event callback does not replace
the concrete failure. The returned error and recovery stage remain authoritative.

Not every failure has a detailed event. Boot-region validation, I/O failures,
allocation failures, and other results may still be described only by the
returned error and stage.

The following names omit the common `EXFAT_RESIZE_EVENT_CODE_` prefix.
Unused values are zero.

| Code | `values[0]` | `values[1]` | `values[2]` |
| --- | --- | --- | --- |
| `UNREFERENCED_CLUSTER` | Allocated cluster with no recognized owner | Raw FAT value | Zero |
| `REFERENCED_CLUSTER_MARKED_FREE` | Referenced cluster marked free in the bitmap | Zero | Zero |
| `BAD_CLUSTER_MARKED_FREE` | FAT-marked bad cluster marked free in the bitmap | Zero | Zero |
| `CLUSTER_ALREADY_REFERENCED` | Cluster claimed more than once | Stream's first cluster | Zero-based cluster index within that stream |
| `FAT_CHAIN_INVALID` | Current cluster | Observed next-cluster/FAT value | Chain reason below |
| `ALLOCATION_STREAM_INVALID` | Stream's first cluster | Declared data length in bytes | Stream reason below |
| `DIRECTORY_ENTRY_INVALID` | Containing directory's first cluster | Logical primary-entry offset in bytes | Directory reason below |
| `DIRECTORY_ENTRY_UNSUPPORTED` | Containing directory's first cluster | Logical primary-entry offset in bytes | Raw unsupported entry type |
| `BITMAP_MISSING` | Root directory's first cluster | Zero | Zero |
| `BITMAP_TOO_SHORT` | Bitmap's first cluster | Declared length in bytes | Required length in bytes |
| `RESERVED_FAT_ENTRY_INVALID` | Reserved FAT entry index | Raw FAT value | Zero |

Cluster numbers refer to the filesystem view being checked. During preflight,
they use the original filesystem's numbering, even when growth uses a remapped
in-memory ownership model. Directory rewriting uses the view being rewritten.
A directory-entry offset is relative to the logical start of that directory,
not a physical device offset; for an entry set it identifies the primary entry.
Raw FAT values and entry types are unsigned values, conventionally displayed
in hexadecimal. A repeated cluster claim can indicate a loop, shared directory,
or cross-link; it does not identify both owners. A bad-cluster marker is a FAT
observation, not a new physical-media diagnosis.

Reason identifiers are permanent, extensible numeric values. Applications must
tolerate unknown reasons as well as unknown event codes. The following names
omit each family's common prefix:

| Family and prefix | Reason | Meaning |
| --- | --- | --- |
| Chain: `EXFAT_RESIZE_CHAIN_` | `EARLY_END` | End-of-chain occurs before the declared allocation ends |
| | `INVALID_LINK` | A FAT link is not a valid cluster or permitted end marker |
| | `MISSING_END` | The declared allocation ends without an end-of-chain marker |
| | `LENGTH_LIMIT` | Traversal exceeds the permitted chain length |
| Stream: `EXFAT_RESIZE_STREAM_` | `EMPTY_WITH_CLUSTER` | An empty stream has a nonzero first cluster |
| | `INVALID_FIRST_CLUSTER` | The first cluster is outside the cluster heap |
| | `CONTIGUOUS_RANGE` | A contiguous allocation extends outside the cluster heap |
| | `LENGTH_EXCEEDS_VOLUME` | The declared allocation requires more clusters than the volume contains |
| Directory: `EXFAT_RESIZE_DIRECTORY_` | `CHECKSUM` | The entry-set checksum does not match |
| | `SECONDARY_COUNT` | The file entry has an invalid secondary-entry count |
| | `TRUNCATED_SET` | The directory ends before a complete entry or entry set can be read |
| | `ENTRY_ORDER` | A secondary entry is missing, misplaced, or duplicated |
| | `ENTRY_FLAGS` | Entry allocation flags are inconsistent with its type |
| | `VALID_LENGTH` | ValidDataLength exceeds DataLength |
| | `LENGTH_MISMATCH` | A directory's ValidDataLength and DataLength differ |
| | `TOO_LARGE` | A directory exceeds the supported exFAT directory-size limit |
| | `EMPTY_NO_FAT_CHAIN` | An empty stream is marked NoFatChain |
| | `MISPLACED_SYSTEM_ENTRY` | A root-only entry occurs in another directory |
| | `DUPLICATE_BITMAP` | More than one allocation-bitmap entry is present |
| | `SYSTEM_ALLOCATION` | A bitmap or upcase entry has an invalid allocation |
| | `VOLUME_GUID` | A Volume GUID entry has an invalid location or structure |
| | `UNEXPECTED_ENTRY` | An unexpected directory-entry type is present |
| | `ALLOCATION_CHANGED` | A directory entry no longer matches the allocation expected for rewriting |

### Formatting messages

The library supplies default English descriptions for results and events:

```c
const char *exfat_resize_error_string(enum exfat_resize_error error);

void exfat_resize_format_event(
    const struct exfat_resize_event *event, char *buffer, size_t capacity);
```

`exfat_resize_error_string` returns an immutable string with static lifetime,
or `"unknown error"` for an unknown value. Do not free or modify it.

`exfat_resize_format_event` writes a message without an application prefix,
severity prefix, device path, or trailing newline. A 256-byte buffer holds every
complete message, including the terminating NUL, even for maximum numeric
values and unknown codes or reasons. A smaller buffer receives a truncated,
NUL-terminated message. `event` and `buffer` must be nonnull, and `capacity`
must be greater than zero. The `capacity` bytes starting at `buffer` must not
overlap any byte of the event object designated by `event`. The function has no return
value and does not report truncation. Unknown codes or reasons produce a numeric
fallback that preserves diagnostic context.

Both helpers perform no allocation or device access, retain no caller state,
and can be called concurrently or from `report_event`. For example:

```c
static void report_event(void *context, const struct exfat_resize_event *event)
{
    char message[256];
    (void)context;
    exfat_resize_format_event(event, message, sizeof(message));
    /* Pass message and event->level to the application's logger. */
}
```

Consumers may instead translate or present structured codes and values directly.
Codes, reason identifiers, and payload meanings are the machine-readable
contract; English wording may improve between releases and must not be parsed.

## Results and recovery stages

The returned `enum exfat_resize_error` describes why execution stopped.
`EXFAT_RESIZE_SUCCESS` means the resized clean target was synchronized.
`EXFAT_RESIZE_CANCELLED` means a cooperative request was observed. Other
values distinguish invalid arguments or filesystem state, unsupported
features, bounds and arithmetic failures, allocation failure, I/O failure, and
an internal invariant failure. The public header provides the concise meaning
of every result constant.

When `stage` is nonnull, the library always stores the recovery boundary
reached, including for invalid arguments and failures:

| Stage | Durable meaning | Recovery after failure |
| --- | --- | --- |
| `PREFLIGHT` | No filesystem write was attempted | Correct the reported problem and retry when appropriate |
| `PREPARING` | The source layout remains authoritative | Run a filesystem checker before retrying |
| `RESIZING` | Authoritative source metadata may have been overwritten | Restore the verified backup |
| `FINALIZING` | The complete target was synchronized; final dirty state is uncertain | Run a filesystem checker and do not retry the resize |
| `COMPLETED` | The resized clean target was synchronized | Use the resulting filesystem |
| `SOURCE_READY` | Shrink was cancelled and the clean original-size filesystem was synchronized | Use it or retry shrink; do not reduce backing storage |

The stage is deliberately conservative when a write reports failure: the
library selects the new stage before attempting the first write carrying that
stage's risk. See [Resize transaction](TRANSACTION.md) for exact write and
synchronization ordering.

## Concurrency and callback lifetime

The library does not invoke callbacks concurrently within one public call and
performs no synchronization between calls. Concurrent calls must use different
backing devices. Shared callback state must support the caller's chosen
concurrency and the monitor's external request source.

A callback must not call back into the active resize. Callback functions and
contexts remain caller-owned and must stay valid until return. The library
retains no device, allocator, monitor, stage, event, buffer, or context pointer
after its documented lifetime.

## Building and linking

To build, test, and install only the library, run from the repository root on
Linux, macOS, or Windows. Replace `<prefix>` with an absolute installation path:

    cmake -S . -B build-library -DCMAKE_BUILD_TYPE=Release -DEXFAT_RESIZE_BUILD_CLI=OFF -DEXFAT_RESIZE_BUILD_TESTS=ON
    cmake --build build-library --config Release --parallel
    ctest --test-dir build-library --build-config Release -L library --output-on-failure --no-tests=error
    cmake --install build-library --config Release --component Development --prefix "<prefix>"

Configure your consumer with `-DCMAKE_PREFIX_PATH="<prefix>"`, then link:

```cmake
find_package(exfat_resize 2.0 CONFIG REQUIRED)
target_link_libraries(your_target PRIVATE exfat_resize::exfat_resize)
```

For in-tree use, `add_subdirectory()` provides the same target.

Installed CMake packages use same-major version compatibility; the
`find_package` example above requests a compatible 2.x release.

The project distributes a static library. Build consumers with the header and
library from the same release and with ABI-compatible compiler settings for the
target platform. Separately compiled artifacts from different releases or
deliberately different compiler ABIs are not promised to interoperate.

## Compatibility and migration from 1.x

The public C API remains source compatible throughout a major release series.
Incompatible source changes require another major release. New event codes may
be added during 2.x because callers are required to tolerate unknown codes.

Version 2.0 deliberately removes `struct exfat_resize_options`. In 1.x, the
allocator was nested in that structure and `exfat_resize` took four arguments:

```c
struct exfat_resize_options options = {
    .allocator = allocator
};

error = exfat_resize(&device, target_size, &options, &stage);
```

In 2.x, pass the required allocator and optional monitor as separate primary
arguments:

```c
struct exfat_resize_monitor monitor = {
    .context = monitor_context,
    .cancellation_requested = cancellation_requested,
    .report_event = report_event
};

error = exfat_resize(&device, target_size, &allocator, &monitor, &stage);
```

Pass null for `monitor` when neither callback is needed. The function keeps the
same symbol name, but the removed options tag and the five-argument declaration
make old source fail explicitly at compile time. Recompile callers against the
matching 2.x header and static library; do not reuse a 1.x object file.
