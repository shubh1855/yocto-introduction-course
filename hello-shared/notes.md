# ARM64 shared-library homework

Toolchain: `aarch64-linux-gnu-gcc` 16.2.0 and `aarch64-linux-gnu-readelf` 2.47.

Build from `hello-shared/` with `make clean` followed by
`make CROSS_COMPILE=aarch64-linux-gnu-`. The complete clean build is in
`build.log`; architecture and ELF checks are in `verification.txt`.

`message.o` is compiled with `-fPIC`, which makes code suitable for loading
a shared library at different memory addresses. `hello` links with
`-lmessage`; it does not contain `message.c`.

`file` identifies both outputs as ARM AArch64. An x86_64 host cannot run
AArch64 instructions directly, even though it successfully cross-compiled them.

`hello` has a `NEEDED` entry for `libmessage.so`. Its `print_message` symbol
is undefined and is defined in `libmessage.so`. The library uses `puts`,
which is supplied by `libc.so.6`.

`hello` has `RUNPATH` set to `$ORIGIN`. The runtime loader therefore looks
for `libmessage.so` in the same directory as `hello`, with no host-specific
absolute path.

No build problems occurred. The optional hardware run was not performed.
An additional emulated ARM64 run with QEMU succeeded; see `qemu-run.txt`.
