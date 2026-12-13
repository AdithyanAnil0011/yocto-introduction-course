Cross-Compiled C Application and Shared Library

Development Environment

Host: Ubuntu Linux (x86_64) running in VirtualBox
Target architecture: AArch64 (ARM64 Linux)
Toolchain: Bootlin AArch64 glibc stable-2024.05-1
GCC version: 13.3.0
Toolchain prefix: aarch64-linux-
Build system: GNU Make

Build Commands

export PATH="$HOME/embedded_linux/lecture01/aarch64--glibc--stable-2024.05-1/bin:$PATH"
export CROSS_COMPILE=aarch64-linux-
make clean
make
