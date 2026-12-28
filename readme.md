# Anomalous Darwin veil

This pre-alpha Ny service handles BSD write and exit for the Anomalous
x86-64 Mach-O test program. It runs in its own user address space. The
caller first tries an invalid descriptor, checks the error, writes ten
bytes to standard output, checks the count and exits with status zero.
The guest accepts one project-built executable. Dynamic loading, Mach IPC
and general macOS applications remain outside this test.

## How it works

`darwin_veil.ny` reads one 56-byte request containing the selector and six
arguments. It refuses the first write with positive `EBADF` (9) and carry
set, then accepts the retry on descriptor 1 with carry clear. On exit it
asks the kernel to terminate the caller. `entry.S` initializes the Ny heap
once and carries each invocation sequence through the native gates. When
the next trap arrives, the service finishes the previous Ny context and
checks its outcome before starting a fresh one. An unexpected outcome
or a return from exit stops the service.
`vessel.ld` separates the read-execute image from cleared private state
and heap pages. The kernel owns the caller's saved frame and validates
the reply before resuming it.

## Build and test

Use an [Anomalous](https://github.com/exec-software/exec-anomalous)
checkout that pins this revision at `vessels/darwin-veil`. Run
`./setup.sh` from its root and install the guest SDK specified in
`docs/optional-runtime.md`. The guest build checks the pinned compiler,
assembler, interpreter, manifest and freestanding runtime. The smoke
test also requires QEMU x86-64.

From the Anomalous root, run these commands.

```sh
./djinn run -- darwin-veil-policy
./djinn run -- darwin-application-image
./djinn run -- darwin-application-smoke
```

The policy check exercises 14 outcomes on the host and verifies the
object's imports. It can report a skip if the SDK is absent. The guest
build requires that SDK. The smoke test boots with 96 and 320 MiB,
checks that the refused write contributes no output and the retry produces
a single `anomalous` line, and verifies exit and resource cleanup. The
parent repository describes the original guest contract in
[ADR 0266](https://github.com/exec-software/exec-anomalous/blob/codex/darwin-split-run/docs/adr/0266-run-a-static-darwin-program-through-a-ny-veil.md)
and the checked replies in
[ADR 0267](https://github.com/exec-software/exec-anomalous/blob/codex/darwin-split-run/docs/adr/0267-check-darwin-bsd-replies-in-the-caller.md).

## Package the source

Use the [Execute Starter Kit](https://github.com/exec-software/exec/blob/b1544f1ca078d34c90cca51ac9e07c5f2b9795e1/docs/projects.md)
with `KIT` set to its absolute checkout path. Inspection, checking and
source packaging work in a standalone clone. The build and test recipes
use the commands above.

```sh
"$KIT/.execute/djinn.an" inspect --project "$PWD"
"$KIT/.execute/djinn.an" check --project "$PWD"
"$KIT/.execute/djinn.an" package --project "$PWD"
```

The initial commit preserves the exact [original source tree](https://github.com/exec-software/exec-anomalous/tree/bf6f6efb24af3ba1030d6426e3b54ba278bbeab0/vessels/anomalous-darwin-veil).
Earlier changes remain in the [Anomalous history](https://github.com/exec-software/exec-anomalous/commits/bf6f6efb24af3ba1030d6426e3b54ba278bbeab0/vessels/anomalous-darwin-veil).
