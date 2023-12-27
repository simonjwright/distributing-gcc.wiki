The compiler and tools install under the "prefix" `/opt/gcc-M.N.P-arch/`, for example `/opt/gcc-13.2.0-aarch64`. Some older releases for Intel (`x86_64`) omit the `-arch`. 

From here on, we're going to take `/opt/gcc-13.2.0-aarch64` as our exemplar.
 
The executables (for example, `gnatmake`) are in the `bin/` subdirectory, so we need to have `/opt/gcc-13.2.0-aarch64/bin` on the `PATH`.

