# New File Hierarchy [Draft]

GotoLinux's reorganizes the standard file hierarchy to bring the layout into modernity. It achieves this by focusing on three primary goals:

1. Using modern semantics and subdivisions instead of relying on artifacts of a bygone era.
2. Promoting users over operating systems.
3. Giving vendors and software an independent footing.

We will explain these more thoroughly below.

## Users First

The root directory of Goto file hierarchy is quite different from the FHS and all other file system layouts. Rather then starting with divisions of the operating system, Goto starts with the first division that really matters --users and by extension user groups. If are system has but two users, lets name them Joe and Peter, then our root directory, in its simplest form might look like this:

    /all/
    /tom/
    /mary/
    /machine/

In this root directory we have two user directories, `tom` and `mary`, and one user group directory, `all`, which the omnipresent group shared by all users. Note the last entry, `machine`. This is not a user or a group, but a singular entry the hold contents relevant to the physical computer itself and it's fixed configuration, which include the core *Kickstart OS*, bootloader scripts and partition mount points.

## Users

User directories have a standard layout separating ...

    /tom/
      data/
      files/
      hosts/
      software/

Notice that a user can have personal hosts as well as personal installations of software. 

## Groups

Groups are essentially the same as users, but rather then hold the resources of a single user, they are shared between multiple users.

    /all/
      data/
      files/
      hosts/
      software/

## Hosts

Hosts embody *operating environments*. They are operating systems.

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
