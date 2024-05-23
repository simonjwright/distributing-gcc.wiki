As distributed, the cross compiler package (e.g. `gcc-14.1.0-aarch64-arm-eabi.pkg`) installs on top of the native compiler. There are several reasons for this:

* compiler tools (e.g. `gprbuild`, `gnatpp`) only need to be distributed with the native compiler,
* the distribution package is much simplified.

Up until the GCC 14 release, the compilers couldn't safely be moved, because of issues [like this](https://github.com/simonjwright/building-gcc-macos-arm-eabi/issues/1) locating shared libraries (`.dylib`s). These issues have now been resolved, so that the suites can be safely moved (but, still, only after installation, not as part of it).

If you want to keep the compiler somewhere other than the default, the simplest way is to move it after installation. You can move the native and the cross compiler to different places, but remember that both will need to be on the `PATH`.

It is possible to extract the contents of the distribution `.dmg`, using `p7zip` from Homebrew or MacPorts, or Apple's `xar`. The actual software is held in the file `Payload`, which is a `cpio` archive.
