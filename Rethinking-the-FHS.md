# Rethinking the FHS

Lets reconsider the standard file hierarchy of system afresh by asking a few questions and making some derivative observations.

1. Are programs really different than any other types of file(s)? Generally we think of programs being installed at the system level under `/usr` and shared by all users. Whereas most other files tend to be kept in `home`, belonging to a particular user. But anyone who has used a Linux system extensively and at a deep level knows that programs can and do get installed under a user's home directory. These programs, like other home files are essentially private to the user.

2. Why are most media files private anyway? If you think about it, many files we keep in out home directories may just as well be shared with the rest of the users of the system. We don't often consider this because most home computers tend to have a single dominate user, or multiple users just share a single account. This occurs more often on corporate servers, but the in these case special methods of file sharing are generally employed via the network, such as FTP or SCM systems. Until recently these approaches even lacked standards with regard to the FHS, until `srv/` was finally introduced.

Taking these idea into consideration, I have began to rethink the file hierarchy.

```
  /System/
    Kernel/
    Mount/
    Settings/
    Variable/
    Temporary/
  /Share/
    Depot/
    Desktop/
    Files/
    Media/
    Programs/
    Settings/
    Variable/
    Temporary/
  /Users/
    foo/
      Depot/
      Desktop/
      Files/
      Media/
      Programs/
      Settings/
      Variable/
      Temporary/
```

In this layout, `Share` is available to everyone in the system, and has the same layout as each user's directory. `Media` and `Files` are separate for entertainment content, such a movies and music, as opposed to personal files. Programs, then, no longer reside in the root, but part of shared content, and users can have personal programs just as easily.

A noticeable problem with this layout however is that it prevents all the Variable and especially Temporary directories from mounting to a single mount point. It also makes it somewhat awkward for certain shared directories such as `/Share/Programs` to be mounted to the SSD, while others are not (due to size constraints on the SSD for example). 

One solution to this is to invert the design. Each directory, `Depot`, `Desktop`, and so on, could be moved to the root and each would have the same sub-directory structure: `Share` and `Users`. That is interesting because it largely reflects the root layout of the current FHS (less the esoteric names)

```
  usr  -> Programs
  etc  -> Settings
  home -> Files
  var  -> Variable
  tmp  -> Temporary
```

Not that these are precisely the same, clearly. But they do demonstrate a similar structure. Another advantage is that it prevents end-users from "mucking-up" their home directories and not keeping to this structure.

We may be on to something here. In the next post we will consider this layout in more detail to see if it meets the project's goals.
