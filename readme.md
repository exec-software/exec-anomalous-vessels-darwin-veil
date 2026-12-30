# Anomalous Darwin veil

This pre-alpha Ny service handles BSD write and exit for x86-64 Darwin
programs in isolated Anomalous guests. A C `main(void)` can write to
standard output up to eight times and return zero through the runtime.
The descriptor test first checks an invalid descriptor and then retries
once on stdout.
The guest admits only the selected test contract. Mach IPC and general
macOS applications remain outside this service.

## How it works

`darwin_veil.ny` reads one 56-byte request containing the selector and six
arguments. A write on an invalid descriptor receives positive `EBADF`
(9) with carry set. A permitted write on descriptor 1 returns the
accepted byte count with carry clear. On exit it
asks the kernel to terminate the caller. `entry.S` initializes the Ny heap
once and carries each invocation sequence through the native gates. When
the next trap arrives, the service finishes the previous Ny context and
checks its outcome before starting a fresh one.

The service keeps the remaining write count in R12, a callee-saved
register in the veil's own context. Each successful write uses one
slot. An initial refusal leaves exactly one slot for the retry. Once
the slots are used, only the terminal invocation remains. A later
refusal, an unknown outcome or a return from that terminal invocation
stops the service. The kernel checks the admitted caller's sequence
and byte limits before dispatching the next request.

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

The host tests exercise the Ny policy and verify the object's imports.
They explicitly skip when the SDK is absent. The guest build requires
that SDK. The smoke test boots with 96 and 320 MiB and checks that
the refused write contributes no output before the successful retry.

For the direct write, use the Dimension kit's `make darwin-main-guest`
with its matching Anomalous checkout and Darwin runtime. The program
writes `Hello, Darwin!` followed by a newline, returns through the entry
shim and exits with status zero. The guest must report one successful
write and one exit, with no refused write. For a returning client that
writes several times, check one successful reply per write and a single
exit. The guest must reject a ninth write before dispatch. Every test
requires complete resource cleanup.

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
