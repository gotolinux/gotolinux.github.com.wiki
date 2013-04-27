# Welcome to GotoLinux!

## Project Design Goals

* **New File Hierarchy Standard** - GotoLinux has a file system layout based on that of GoboLinux. GoboLinux pioneered a smart, progressive file layout standard that pushes past the outdated and entrenched FHS. Among others innovative design allows multiple versions of the same program to be installed without file conflicts.

* **Cryptographic Packaging** - Use the Nix package manager as a basis, GotoLinux's packaging system will allow multiple versions and even multiple configurations of the same program to reside and even run on the same system at the same time.

* **Lightweight Pristine Core** - Borrowing from innovations of TinyCore Linux, GotoLinux is a lightweight distribution with a pristine core image that is never altered. All applications installed beyond the core are stored independently and applied dynamically.

* **Rolling Releases** - Like Arch Linux, all applications outside of the core are released on a continuous basis, and with the minimum customization.

* **Promote Scripting Languages** - Promotes the use of scripting languages such as Javascript, Coffeescript, Lisp and Ruby and so forth, over more traditional compiled programs written in C/C++ and Java wherever possible.

* **Advanced File Management System** - GotoLinux provides a high-level system for accessing user files. Each file is assigned a GUID (global unique id) and is saved via this number. Links are then used to tie the file into variant groups, e.g. the usual hierarchical location, and a content based checksum, which allows the file system manager to identify and eliminate duplicate files.

* **Advanced User Interface** - Built on web technologies, GotoLinux provides a single coherent interface for the primary uses of a computer. The underlying idea of the system is that Data is fundamental, not Apps. Apps are simply Views and Tools for working with Data.

* **Scriptable Window Manager** - While not available in the early versions, ultimately a window manager built on web technologies is planned.

## Development Blog

It is our intent to document as much of the thought process that goes into designing and development GotoLinux as possible.

* 2013-04-28 [[Core Values]]
* 2013-04-22 [[Refinements to the File System]]
* 2012-12-20 [[Next Gen File Management]]
* 2012-12-19 [[Nixing It Up]]
* 2012-12-18 [[Closer Look at Programs]]
* 2012-12-17 [[The Opinionated Hierarchy]]
* 2012-12-16 [[Rethinking the FHS]]
* 2012-12-14 [[First the File Hierarchy]]


## External Resources

This is a list of important resources that have a part to play in the design and development of GotoLinux.

* [GoboLinux](http://www.gobolinux.org/)
* [TinyCore](http://distro.ibiblio.org/tinycorelinux/welcome.html)
* [Nix](http://nixos.org/)
* [LFS](http://www.linuxfromscratch.org/lfs/)

