The compiler and tools install under the "prefix" `/opt/gcc-M.N.P-arch/`, for example `/opt/gcc-14.1.0-aarch64`. Some older releases for Intel (`x86_64`) omit the `-arch`. 

Note, that since our GCC 14 releases, you can [move the compiler](MovingTheCompiler.md) after installation.

From here on, we're going assume you have the compiler installed at `/opt/gcc-14.1.0-aarch64`.
 
The executables (for example, `gnatmake`) are in the `bin/` subdirectory, so we need to have `/opt/gcc-14.1.0-aarch64/bin` on the `PATH`; preferably at the front!

## For Terminal use ##

For both shells, the change here affects future Terminal windows, so after application, close the current window(s) and open a new one.

### `bash` ###

Insert
```
export PATH=/opt/gcc-14.1.0-aarch64/bin:$PATH
```
in your `~/.bash_profile_common`.

### `zsh` ###

Likewise, but in `~/.zshrc`.

See [here][ZSH] for helpful information on moving to `zsh`.

[ZSH]: https://scriptingosx.com/2019/06/moving-to-zsh/

## For Emacs ada-mode ##

(TBD)

## For GNAT Studio ##

(TBD)

## For VS Code ##

(TBD)
