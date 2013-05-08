# New File Hierarchy [Draft]

## Overview

GotoLinux's reorganizes the standard file hierarchy to bring the layout into modernity. It achieves this by focusing on three primary goals:

1. Using modern semantics and subdivisions instead of relying on artifacts of a bygone era.
2. Giving vendors and software an independent footing.
3. Promoting users over operating systems.

We will explain these more thoroughly below.

### Inspirations

The design of Goto's file hierarchy derives predominately from GoboLinux and objectroot.

### Software

...

### User-centric

The root directory of Goto file hierarchy is quite different from the FHS and all other file system layouts. Rather then starting with divisions of the operating system, Goto starts with the first division that really matters --users and by extension user groups. If are system has but two users, lets name them Joe and Peter, then our root directory, in its simplest form might look like this:

    /all/
    /tom/
    /mary/
    /machine/

In this root directory we have two user directories, `tom` and `mary`, and one user group directory, `all`, which the omnipresent group shared by all users. Note the last entry, `machine`. This is not a user or a group, but a singular entry the hold contents relevant to the physical computer itself and it's fixed configuration, which include the core *Kickstart OS*, bootloader scripts and partition mount points.

One of the things that might first strike someone about the organization of software in the system is that can be installed in any number of places within the hierarchy --a user, group or host, each can have their own installs of software. Naturally one would think that this could lead to a great deal of redundancy and wasted disk usage. Indeed, imagine if a system had 100 users and each had their own install of Firefox. That would certainly be very wasteful!

However, this is where Goto's philosophy of letting the computer do the work comes in. It should not be necessary for us to organize the file hierarchy in a non-user centric way just to accommodate a computers inability to optimize hard disk space with regards to redundant data. Instead we need to teach the computer to address this at a lower level. While it is only common sense for an administrator to install Firefox once in a shared group, it should not be a prerequisite for the resources of a system to be well utilized.


## Directory Layout

### Users

User directories have a standard layout separating ...

    /tom/
      data/
      files/
      hosts/
      software/

Notice that a user can have personal hosts as well as personal installations of software. 

### Groups

Groups are essentially the same as users, but rather then hold the resources of a single user, they are shared between multiple users.

    /all/
      data/
      files/
      hosts/
      software/

### Data

Data is a location for applications to save data. Such files can include settings, games scores, etc. 
Its function is equivalent to traditional home dot files, XDG's `.config` and more generally as a
per-user form of `var/`.

### Files

Files are free space for users and administrators of groups to put any file they like organized in any fashion.

### Hosts

Hosts embody *operating environments*. Essentially they are operating systems. The Kickstart OS first boots handling authentication of the user and allowing the user to select from the hosts available to them --either in their own user directory or in a group to which they belong. 

      hosts/
        debian7/
          bin/
          ...
          var/
        goto/
          library/
            api/
            fonts/
            ...
          settings/
          software/

Notice is the example there is an installation of Debian Wheezy. What lies under this directory is everything a typical Debian install would have, from `bin` to `var`. The only distinction from a traditional Debian install is that certain directories, such as `debian7/home/tom` may link back
the to higher hierarchy, i.e. `/tom/files`.

Hosts can be utilized in one of four modes.

1. If the the host is Linux-based, as is the Kickstarter OS, then it can be hosted in a *chroot* environment. This is the simplest type of hosting and offers only basic safe-guards in limiting the users access to the rest of the system.

2. An alternative for Linux-based systems is a *Linux container*. This a highly secure form of the chroot approach.

3. The third alternative is the use of a virtual machine. This is recommended for non-Linux systems. The virtualization can be handled by VMware, VirtualBox, KVM, Xen, Qemu, etc.

4. Lastly, the host can be *retro-booted* to take over the system. This is handled via a soft-reboot
pre-configured to reboot into the host system. This approach has very little in the way of safe-guards since it allows the host to fully takeover the machine, but it also removes any intermediary system from slowing or interfering in its operation, which may be necessary in some cases.
