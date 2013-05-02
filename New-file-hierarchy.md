# New File Hierarchy [Draft]

GotoLinux's reorganizes the standard file hierarchy to bring the layout into modernity. It achieves this by focusing on three primary goals:

1. Using modern semantics and subdivisions instead of relying on artifacts of a bygone era.
2. Promoting users over operating systems.
3. Giving vendors and software an independent footing.

We will explain these more thoroughly below.

# Users First

The root directory of Goto file hierarchy is quite different from the FHS and all other file system layouts. Rather then starting with divisions of the operating system, Goto starts with the first division that really matters --users and by extension user groups. If are system has but two users, lets name them Joe and Peter, then our root directory, in its simplest form might look like this:

    /tom/
    /mary/
    /common/
    /machine/

In this root directory we have two user directories, `tom` and `mary`, and one user group directory, `common`, which the omnipresent group always shared by all users. Note the last entry, `machine`. This is not a user or a group, but a singular entry the hold contents relevant to the physical computer itself and it's fixed configuration, basic examples being bootloader scripts and partition mount points.

A user directory

    /tom/
      data
      files
      hosts/
        debian
      software/
        apache.org/
          apache2

Some things to notice about Tom's user directory. First notice there is a installation of Debian under `hosts`. What lies under this directory is everything a typical Debian install would have, from `bin` to `usr`. Notice also that tom has a personal installation of .... software package. ...

The common group

    common/
      hosts/
        goto/
          library/
            api/
            fonts/
          settings/
