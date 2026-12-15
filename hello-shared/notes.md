# Homework Notes: Cross-Compiled C App and Shared Library

## Toolchain and Build

- **Host:** x86_64 Linux
- **Toolchain:** Bootlin AArch64 cross-toolchain (`aarch64-linux-gcc` 15.3.0, `aarch64-linux-readelf`)
- **Build commands:**
  ```bash
  export CROSS_COMPILE=aarch64-linux-
  make clean && make
