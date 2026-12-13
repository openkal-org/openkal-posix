# openkal-posix: what each version changed

Newest first, as the README kept them before it was shortened; the README states the current release.

## What 0.3.0 changes (openkal 0.27)

openkal 0.27 converges the surface (its `docs/model.md` is the model, `docs/migration/0.27.md` the
names), and this implementation follows it: what it provided behaves as before under the new names, and what is
new is stated here. `src/general.cpp` holds the
general operations: `kal_close` and `kal_stream_of` dispatch on a handle's kind, `kal_props` on an
interface's position, to the unit that implements each. What 0.26.3 added to `openkal.process` and this
implementation does not claim --- the terminal's foreground --- is refused with `kal_err_not_supported`. A file
with no name (`KAL_OPEN_ANONYMOUS`) is a shared-memory object unlinked at once. On macOS `kal_env_image`
names the image through the loader (`_NSGetExecutablePath`), so a copy started by a bare name locates
itself and starts another (the suite's relayed preference, openkal 0.26.1).

## What 0.2 changes (openkal 0.26)

**A start is bounded by the system alone** (clause 7.6). This implementation kept
no bound of its own: both vectors of a start are allocated at their measured
size, and a started program reads the vectors the C library gave it. What
changes is the report of the system's refusal. A start whose arguments and
environment exceed what the system admits is answered `E2BIG` by the `exec`
family, and that is now `kal_err_no_space`, where it was `kal_err_io`. Measured
on Linux x86_64 (glibc) with the specification's suite: 2,000 arguments and
2,000 variables reach the started copy, and an argument of 1 MiB is refused
with `kal_err_no_space`; before the change that observation did not hold.

**Observable units are not claimed, as before** (clause 7.18).
`kal_process_props` does not state `KAL_PROCESS_PROP_JOB_OBSERVE`, and
`kal_process_job_create` answers `kal_err_not_supported`; openkal 0.26 requires
the two to agree, and they did.

The manifest declares `openkal = "^0.26.0"`.

## What 0.1.1 corrects

The manifest declares `openkal = "^0.25.0"`. An implementation written against a
patch release of the specification conforms to every later patch of that minor
version (openkal clause 8); with an exact version, a consumer that names openkal
0.25.1 could not resolve with this implementation.
