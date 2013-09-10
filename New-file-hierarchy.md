# New File Hierarchy [Draft]

## Overview

GotoLinux reorganizes the standard file hierarchy to bring the layout into modernity. It achieves this by focusing on three primary goals:

1. Organize the file system using *modern* semantics instead of relying on artifacts of a bygone era.
2. Give software publishers a first-order presence.
3. Promote users over operating systems.

We will explain these more thoroughly below.

### Inspirations

The design of Goto's file hierarchy derives heavily from three other innovative operating system projects: GoboLinux, objectroot and NixOS. 

From GoboLinux, Goto adopts the practice of clearly named directories and an extremely well organized tree, as well as it's approach to package management via the file system. What was not adopted from GoboLinux was capitalized directory names. While capitalized directory names can be pleasant on the eye, it is largely a matter of taste. As such it is really an unnecessary concern. A more optimal solution would be to have file browsers (including the `ls` command) to respect stylization settings which would automatically capitalize entries when viewing them. This approach should suffice, and in some cases work even better then depending on developers to "do the right thing". We should not here that this is possible b/c Goto treats the file system as if it were case insensitive, even though actual letter case are preserved under the hood.

From objectroot Goto adopts an idempotent layout, allowing users, hosts and software to have a greater degree of independence. This makes the system much easier to manage. However Goto does not go quite so far as to to limit hosts and software to a single central disk repository. While it is compelling to have such a repository, it is actually less practical. Since software repositories may also be supplied via network resources, if there were only one possible location for software, it would be more difficult to pool these resources. By allowing for each user or group to have their own software repositories the system is already well equipped to handle such desperate sources.

From NixOS Goto borrows configuration-based packages which allows software installs to reside in repositories independent of the hosts they are utilized by without compatibility issues. One of the issues with objectroot's current design is that it leaves itself open to the possibility of running software compiled for a different architecture then the running host. This will inevitably lead to errors and worse system crashes.


### Software Independence

Software is stored is vendor repositories and compiled, when necessary, against host *configurations* rather then for specific hosts. This is allows hosts with the same configurations to share the same software.

### User-centric

The root directory of Goto file hierarchy is quite different from the FHS and all other file system layouts. Rather then starting with divisions of the operating system, Goto starts with the first division that really matters: users and by extension user groups. If are system has but two users, lets name them Tom and Mary, then our top-level directory, in its simplest form would look like this:

    all/
    unit/
    mary/
    tom/

In this directory we have two user directories, `tom` and `mary`, and one user group directory, `all`, which is the omnipresent group shared by all users. The directory `unit` is not a user or a group, but a singular entry the hold contents relevant to the physical computer itself and it's fixed configuration, which includes the core *Kickstart OS*, bootloader scripts and partition mount points.

<b>TODO</b>: Name `unit` as `self` instead?

User directories have a standard layout separating personal files from application specific data, available hosts and software.

    /tom/
      account/
        cache/
        saves/  (or data/ ?)
        hosts/
        index/
        software/
        settings/
      groups/
      homepage/
      library/
      network/

Notice that a user can have personal hosts as well as personal installations of software. This is atypical for desktop systems, which are more likely to share hosts and software via a group.

Groups are essentially the same as users, but rather then hold the resources of a single user, their content is shared between multiple users.

    /all/
      account/
        cache/
        data/
        files/
        hosts/
        software/
        settings/
      library/
      homepage/
      library/
      network/

It might seem odd that the organization of software in the system allows it to be installed in any number of places within the hierarchy --a user, group or a host, each can have their own installs of software. Naturally one would think that this could lead to a great deal of redundancy and wasted disk usage. Indeed, imagine if a system had 100 users and each had their own install of Firefox. That would certainly be very wasteful!

However, this is where Goto's philosophy of letting the computer do the work comes in. It should not be necessary for us to organize the file hierarchy in a non-user centric way just to accommodate a computers inability to optimize hard disk space with regards to redundant data. Instead we need to teach the computer to address this at a lower level. While it is only common sense for an administrator to install Firefox once in a shared group, it should not be a prerequisite for the resources of a system to be well utilized.


## Directory Layout

### Data

Data is a location for applications to save data. Such files can include settings, games scores, etc. 
Its function is equivalent to traditional home dot files, XDG's `.config` and more generally as a
per-user form of `var/`.

### Files

Files are free space for users and administrators of groups to put any file they like organized in any fashion.

### Library

The library directory in an index of the software directory. It simply makes it possible to find resources with the software by category rather then by vendor and application name. For example, under `library/fonts` one would find links back to locations in `software/` creating a compilation of all available fonts. Likewise for other types of files. Of particular importance is he `api` directory, which in the traditional FHS is called `lib`.

### Hosts

Hosts embody *operating environments*. Essentially they are operating systems. The Kickstart OS first boots handling authentication of the user and allowing the user to select from the (bootable) hosts available to them --either in their own user directory or in a group to which they belong. 

      hosts/
        goto/
          library/
            api/
            fonts/
            ...
          services/
          software/
        debian7/
          bin/
          ...
          var/
        tincore-4.7.iso

Notice is the example there is also an installation of Debian Wheezy. This is called a *foreign host* since it is not a standard Goto host. What lies under this directory is everything a typical Debian install would have, from `bin` to `var`. The only distinction from a traditional Debian install is that certain directories, such as `debian7/home/tom`, may link back the to higher hierarchy, e.g. `/tom/files`.

Hosts can be utilized in one of four modes.

1. If the the host is Linux-based, as is the Kickstarter OS, then it can be hosted in a *chroot* environment. This is the simplest type of hosting and offers only basic safe-guards in limiting the users access to the rest of the system.

2. An alternative for Linux-based systems is a *Linux container*. This a highly secure form of the chroot approach.

3. The third alternative is the use of a virtual machine. This is recommended for non-Linux systems. The virtualization can be handled by VMware, VirtualBox, KVM, Xen, Qemu, etc.

4. Lastly, the host can be *retro-booted* to take over the system. This is handled via a soft-reboot
pre-configured to reboot into the host system. This approach has very little in the way of safe-guards since it allows the host to fully takeover the machine, but it also removes any intermediary system from slowing or interfering in its operation, which may be necessary in some cases.

# New File Hierarchy [Draft]

## Overview

GotoLinux reorganizes the standard file hierarchy to bring the layout into modernity. It achieves this by focusing on three primary goals:

1. Organize the file system using *modern* semantics instead of relying on artifacts of a bygone era.
2. Give software publishers a first-order presence.
3. Promote users over operating systems.

We will explain these more thoroughly below.

### Inspirations

The design of Goto's file hierarchy derives heavily from three other innovative operating system projects: GoboLinux, objectroot and NixOS. 

From GoboLinux, Goto adopts the practice of clearly named directories and an extremely well organized tree, as well as it's approach to package management via the file system. What was not adopted from GoboLinux was capitalized directory names. While capitalized directory names can be pleasant on the eye, it is largely a matter of taste. As such it is really an unnecessary concern. A more optimal solution would be to have file browsers (including the `ls` command) to respect stylization settings which would automatically capitalize entries when viewing them. This approach should suffice, and in some cases work even better then depending on developers to "do the right thing". We should not here that this is possible b/c Goto treats the file system as if it were case insensitive, even though actual letter case are preserved under the hood.

From objectroot Goto adopts an idempotent layout, allowing users, hosts and software to have a greater degree of independence. This makes the system much easier to manage. However Goto does not go quite so far as to to limit hosts and software to a single central disk repository. While it is compelling to have such a repository, it is actually less practical. Since software repositories may also be supplied via network resources, if there were only one possible location for software, it would be more difficult to pool these resources. By allowing for each user or group to have their own software repositories the system is already well equipped to handle such desperate sources.

From NixOS Goto borrows configuration-based packages which allows software installs to reside in repositories independent of the hosts they are utilized by without compatibility issues. One of the issues with objectroot's current design is that it leaves itself open to the possibility of running software compiled for a different architecture then the running host. This will inevitably lead to errors and worse system crashes.


### Software Independence

Software is stored is vendor repositories and compiled, when necessary, against host *configurations* rather then for specific hosts. This is allows hosts with the same configurations to share the same software.

### User-centric

The root directory of Goto file hierarchy is quite different from the FHS and all other file system layouts. Rather then starting with divisions of the operating system, Goto starts with the first division that really matters: users and by extension user groups. If are system has but two users, lets name them Tom and Mary, then our top-level directory, in its simplest form would look like this:

    all/
    unit/
    mary/
    tom/

In this directory we have two user directories, `tom` and `mary`, and one user group directory, `all`, which is the omnipresent group shared by all users. The directory `unit` is not a user or a group, but a singular entry the hold contents relevant to the physical computer itself and it's fixed configuration, which includes the core *Kickstart OS*, bootloader scripts and partition mount points.

<b>TODO</b>: Name `unit` as `self` instead?

User directories have a standard layout separating personal files from application specific data, available hosts and software.

    /tom/
      account/
        cache/
        saves/  (or data/ ?)
        hosts/
        index/
        software/
        settings/
      groups/
      homepage/
      library/
      network/

Notice that a user can have personal hosts as well as personal installations of software. This is atypical for desktop systems, which are more likely to share hosts and software via a group.

Groups are essentially the same as users, but rather then hold the resources of a single user, their content is shared between multiple users.

    /all/
      account/
        cache/
        data/
        files/
        hosts/
        software/
        settings/
      library/
      homepage/
      library/
      network/

It might seem odd that the organization of software in the system allows it to be installed in any number of places within the hierarchy --a user, group or a host, each can have their own installs of software. Naturally one would think that this could lead to a great deal of redundancy and wasted disk usage. Indeed, imagine if a system had 100 users and each had their own install of Firefox. That would certainly be very wasteful!

However, this is where Goto's philosophy of letting the computer do the work comes in. It should not be necessary for us to organize the file hierarchy in a non-user centric way just to accommodate a computers inability to optimize hard disk space with regards to redundant data. Instead we need to teach the computer to address this at a lower level. While it is only common sense for an administrator to install Firefox once in a shared group, it should not be a prerequisite for the resources of a system to be well utilized.


## Directory Layout

### Data

Data is a location for applications to save data. Such files can include settings, games scores, etc. 
Its function is equivalent to traditional home dot files, XDG's `.config` and more generally as a
per-user form of `var/`.

### Files

Files are free space for users and administrators of groups to put any file they like organized in any fashion.

### Library

The library directory in an index of the software directory. It simply makes it possible to find resources with the software by category rather then by vendor and application name. For example, under `library/fonts` one would find links back to locations in `software/` creating a compilation of all available fonts. Likewise for other types of files. Of particular importance is he `api` directory, which in the traditional FHS is called `lib`.

### Hosts

Hosts embody *operating environments*. Essentially they are operating systems. The Kickstart OS first boots handling authentication of the user and allowing the user to select from the (bootable) hosts available to them --either in their own user directory or in a group to which they belong. 

      hosts/
        goto/
          library/
            api/
            fonts/
            ...
          services/
          software/
        debian7/
          bin/
          ...
          var/
        tincore-4.7.iso

Notice is the example there is also an installation of Debian Wheezy. This is called a *foreign host* since it is not a standard Goto host. What lies under this directory is everything a typical Debian install would have, from `bin` to `var`. The only distinction from a traditional Debian install is that certain directories, such as `debian7/home/tom`, may link back the to higher hierarchy, e.g. `/tom/files`.

Hosts can be utilized in one of four modes.

1. If the the host is Linux-based, as is the Kickstarter OS, then it can be hosted in a *chroot* environment. This is the simplest type of hosting and offers only basic safe-guards in limiting the users access to the rest of the system.

2. An alternative for Linux-based systems is a *Linux container*. This a highly secure form of the chroot approach.

3. The third alternative is the use of a virtual machine. This is recommended for non-Linux systems. The virtualization can be handled by VMware, VirtualBox, KVM, Xen, Qemu, etc.

4. Lastly, the host can be *retro-booted* to take over the system. This is handled via a soft-reboot
pre-configured to reboot into the host system. This approach has very little in the way of safe-guards since it allows the host to fully takeover the machine, but it also removes any intermediary system from slowing or interfering in its operation, which may be necessary in some cases.

## Partitioning

One of the objections that might immediately arise from the user-centric layout is the inability to partition user data from system files. But this objection actually belays one of the points of this new layout --in modern systems those lines are blurring! Nonetheless, it is still possible to partition the layout as needed. The trick to mount the root (i.e. `/`) to the partition that would traditionally mount `home`. Then mount `all` to the partition that would traditionally mount `usr`. And mount `unit`, which really should be on a separate partition anyway, as we would `boot`. As for mounting `tmp` locations to a RAM disk, in that case mount the `all` groups temporary path to the RAM disk and then symlink everyone elses temporary location to it.
