This page makes note of [issues](https://github.com/ehennenfent/binja_dynamics/issues) that may be significant stumbling blocks for beginning users.

## Debugger Support
binja_dynamics relies on binjatron, which only supports GDB and LLDB at the moment. See [binjatron's readme](https://github.com/snare/binjatron#caveats) for more details. [At least one issue](https://github.com/ehennenfent/binja_dynamics/issues/2) is currently present with LLDB, so GDB is the default debugger used. GDB must be compiled with Python 2 in order to work correctly with Voltron.

#### Problematic binaries
* Binaries that have been stripped (`man strip`) cause LLDB to segfault. This does not seem to happen in LLDB version 3.9 - however, version 3.8 is the one distributed by `apt`, and Voltron command execution does not seem to work properly with LLDB 3.9 yet. 
* Binaries that execute another program (such as a shell) get stopped in LLDB due to its lack of an equivalent to GDB's follow-fork-mode. Such binaries will also cause GDB to fault, as GDB will attempt to insert a breakpoint into the child process, but this step will usually fail as the child process likely has a different address space than the parent. This can be avoided by simply deleting all the breakpoints, then attempting to continue execution. 

## Platform support
This project has been tested on Ubuntu 16.04, both server edition and desktop edition. While the install script targets the desktop edition, it's possible to get it working on the server edition via X11 forwarding, though some  additional dependencies will likely need to be installed.

Currently, Binary Ninja crashes on OSX whenever it attempts to initialize plugins containing Qt windows that attempt to attach themselves to the main window. No significant effort has yet been dedicated to solving this problem, but it will likely be alleviated eventually should the upcoming UI changes in version 1.2 allow this project to be completely incorporated into Binja's native UI. This should lead to at least partial support on Mac OSX. There are, however, some limitations. The pseudoterminal that allows the Qt window to interact with a binary running in GDB relies on Pythons [pty](https://docs.python.org/2/library/pty.html#pty.openpty) module, which is only fully supported on "some flavors of Unix". However, as LLDB does not require tty redirection, it should _in theory_ be possible to use it instead on OSX, once the Qt crash is fixed.

## Debugger Extensions
binjatron uses [Voltron](https://github.com/snare/voltron) for a clean interface to multiple debuggers. According to Voltron's readme.txt, it plays nicely with gdb extensions such as GEF and PEDA, with a few modifications to prevent the extensions from printing unnecessary data to the debugger console. This has been tested with binja_dynamics with mixed success. It's likely possible to get full functionality, but only after some fiddling. 