# New File Hierarchy [Draft]

## Design Goals

GotoLinux reorganizes the standard Linux File Hierarchy System (FHS) to bring the layout into modernity. It achieves this by focusing on three primary goals:

**User Centricity** - We intend to reorganize the file system to give users priority over their machines. The original FHS was designed by and for operating system engineers at time prior to consumer computing. Even as computers became house hold devices, the file remained predominantly a black box, like the engine of a car that the owner never sees. ...

**Vendor Recognition** - Software vendors are given a ... 

**Contemporary Semantics** - Organize the file system using contemporary terms instead of relying on terse relics of a bygone era.

**Logical Structure** -


## Inspirations

The design of Goto's file hierarchy derives heavily from GoboLinux. GoboLinux is perhaps the first Linux distribution to ....
From GoboLinux, Goto adopts the practice of clearly named directories and an extremely well organized tree, as well as it's approach to package management via the file system.

GotoLinux also  draws inspiration from a variety of other innovative operating system projects such as [SmartOS](), [NixOS]() and [objectroot]().

From objectroot Goto adopts an idempotent layout, allowing users, hosts and software to have a greater degree of independence. This makes the system much easier to manage. However Goto does not go quite so far as to to limit hosts and software to a single central disk repository. While it is compelling to have such a repository, it is actually less practical. Since software repositories may also be supplied via network resources, if there were only one possible location for software, it would be more difficult to pool these resources. By allowing for each user or group to have their own software repositories the system is already well equipped to handle such desperate sources.

From NixOS Goto borrows configuration-based packages which allows software installs to reside in repositories independent of the hosts they are utilized by without compatibility issues. One of the issues with objectroot's current design is that it leaves itself open to the possibility of running software compiled for a different architecture then the running host. This will inevitably lead to errors and worse system crashes.

## Directory Layout

The root directory of Goto file hierarchy is quite different from the FHS and all other file system layouts. Rather then starting with divisions of the operating system, Goto starts with the first division that really matters: users and by extension user groups. If are system has but two users, lets name them Tom and Mary, then our top-level directory, in its simplest form would look like this:

    all/
    mary/
    tom/
    unit/

In this directory we have two user directories, `tom` and `mary`, and one user group directory, `all`, which is the omnipresent group shared by all users. The directory `unit` is not a user or a group, but a singular entry the hold contents relevant to the physical computer itself and it's fixed configuration, which includes the core *Kickstart OS*, bootloader scripts and partition mount points.

User directories have a standard layout separating personal files from application specific data, available hosts and software.

    /tom/
      Account/
        Apps/
        Cache/
        Data/
        Hosts/  (Optional ?)
        Index/
        Setup/
      Groups/
      Homepage/
      Library/
      Network/

Notice that a user can have personal hosts as well as personal installations of software. Of course software and hosts are more likely to share hosts and software via a group.

Groups are essentially the same as users, but rather then hold the resources of a single user, their content is shared between multiple users.

    /all/
      Account/
        Apps/
        Cache/
        Data/
        Hosts/
        Setup/
      Groups/
      Homepage/
      Library/
      Network/
      Public/

It might seem odd that the organization of software in the system allows it to be installed in any number of places within the hierarchy --a user, group or a host, each can have their own installs of software. Naturally one would think that this could lead to a great deal of redundancy and wasted disk usage. Indeed, imagine if a system had 100 users and each had their own install of Firefox. That would certainly be very wasteful!

However, this is where Goto's philosophy of letting the computer do the work comes in. It should not be necessary for us to organize the file hierarchy in a non-user centric way just to accommodate a computers inability to optimize hard disk space with regards to redundant data. Instead we need to teach the computer to address this at a lower level. While it is only common sense for an administrator to install Firefox once in a shared group, it should not be a prerequisite for the resources of a system to be well utilized.

## Directories

### Groups

The Groups directory simply hold symlinks to user groups. Evey Groups directory has at least one entry pointing to `/all`.

    Groups/
      all -> /all

### Homepage

It's the Internet Age, so why doesn't everyone have a personal homepage? While optional, by placing files in this directory, starting with traditional `index.html` the system web server will automatically serve it up under account name.

### Library

The library directory in an index of the Account/Apps software directory. It simply makes it possible to find resources within installed software by category rather then by vendor and application name. For example, under `Library/Fonts` one would find links back to locations in `Apps/`, thus creating a compilation of all available fonts. Likewise for other types of files.

### Network

The Network directory contains links to other computers in your network.

### Account/Apps

The Apps directory hold software installations, there are organized into vendor subdirectories.

### Account/Data

Data is for long term storage by applications to save information. For example a game might want to save a high scores. It is organized by application name. Its function is equivalent to XDG's DATA directory and serves much the same purpose as the traditional `var/` directory.

### Account/Index

The Index directory indexes the contents of Apps directory using symlinks. It is akin to the Library directory but rather then index files according to type, they are index according to standard install locations of the original FHS. This is how GotoLinux is able to remain compatible with legacy system. If you are familiar with GoboLinux, the Index directory is the same as Gobo's Links directory.

### Account/Setup

Setup used to store application configuration files. ts function is equivalent to traditional home dot-files and XDG's $XDG_CONFIG_HOME (~/`.config`) directory.

### Account/Hosts

Hosts embody *operating environments*. Essentially they are operating systems. The Kickstart OS first boots handling authentication of the user and allowing the user to select from the (bootable) hosts available to them --either in their own user directory or in a group to which they belong. 

      Hosts/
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

Notice is the example there is also an installation of Debian Wheezy. This is called a *foreign host* since it is not a standard Goto host. What lies under this directory is everything a typical Debian install would have, from `bin` to `var`. The only distinction from a traditional Debian install is that certain directories, such as `debian7/home/tom`, may link back to the higher hierarchy, e.g. `/tom/files`.

Hosts can be utilized in one of four modes.

1. If the the host is Linux-based, as is the Kickstarter OS, then it can be hosted in a *chroot* environment. This is the simplest type of hosting and offers only basic safe-guards in limiting the users access to the rest of the system.

2. An alternative for Linux-based systems is a *Linux container*. This a highly secure form of the chroot approach.

3. The third alternative is the use of a virtual machine. This is recommended for non-Linux systems. The virtualization can be handled by VMware, VirtualBox, KVM, Xen, Qemu, etc.

4. Lastly, the host can be *retro-booted* to take over the system. This is handled via a soft-reboot
pre-configured to reboot into the host system. This approach has very little in the way of safe-guards since it allows the host to fully takeover the machine, but it also removes any intermediary system from slowing or interfering in its operation, which may be necessary in some cases.

## Considerations

### Partitioning

One of the objections that might immediately arise from the user-centric layout is the inability to partition user data from system files. But this objection actually belays one of the points of this new layout --in modern systems those lines are blurring! Nonetheless, it is still possible to partition the layout as needed. The trick to mount the root (i.e. `/`) to the partition that would traditionally mount `home`. Then mount `all` to the partition that would traditionally mount `usr`. And mount `unit`, which really should be on a separate partition anyway, as we would `boot`. As for mounting `tmp` locations to a RAM disk, in that case mount the `all` groups temporary path to the RAM disk and then symlink everyone else's temporary location to it.

### Capitalized Directory Names

Capitalized directory names is becoming more common place.... Goto is no exception. But Goto will offer some flexibility (b/c if you are like me you prefer all one case). Our approach is to have file browsers (including the `ls` command) to respect stylization settings which would automatically style entries when viewing them. This approach should suffice, and in some cases work even better then depending on developers to always "do the right thing". Ultimately Goto should be able to treat the file system as if it were altogether case insensitive, even though actual letter case are preserved under the hood.

### Software Independence

Software is stored is vendor repositories and compiled, if necessary, against host *configurations* rather then for specific hosts. This allows hosts with the same configurations to share the same software.
