# Rethinking the FHS

Lets reconsider the standard file hierarchy of system afresh by asking a few questions and making some derivative observations.

1. Are programs really different than any other types of file(s)? Generally we think of programs being installed at the system level under `/usr` and shared by all users. Whereas most other files tend to be kept in `home`, belonging to a particular user. But anyone who has used a Linux system extensively and at a deep level knows that programs can and do get installed under a user's home directory. These programs, like other home files are essentially private to the user.

2. Why are most media files private anyway? If you think about it, many files we keep in out home directories may just as well be shared with the rest of the users of the system. We don't often consider this because most home computers tend to have a single dominate user, or multiple users just share a single account. This occurs more often on corporate servers, but the in these case special methods of file sharing are generally employed via the network, such as FTP or SCM systems. Until recently these approaches even lacked standards with regard to the FHS, until `srv/` was finally introduced.

Taking these idea into consideration, I have began to rethink the file hierarchy. Consider this structure:

```
  /System/
    Boot/
    Devices/
    Modules/
    Objects/
    Status/
    Settings/
    Variable/
    Temporary/
  /Share/
    Depot/
    Desktop/
    Media/
    Programs/
    Settings/
    Variable/
    Temporary/
  /Users/
    foo/
      Depot/
      Desktop/
      Media/
      Programs/
      Settings/
      Variable/
      Temporary/

```

A noticeable problem with this layout however is that it prevents all the Variable and Temporary directories from mounting to a single mount point. It also makes it somewhat awkward if `/Share/Programs` is mounted to the HDD, while the rest of `/Share` is not because of size constraints on the SSD. One solution this is to invert the design.

```
  /Depot/
    Share/
    Users/
      foo/
  /Media/
    Share/
    Users/
      foo/
  /Programs/
    Share/
    Users/
      foo/
  /Settings/
    Share/
    Users/
      foo/
  /Variable/
    Share/
    Users/
      foo/
  /Temporary/
    Share/
    Users/
      foo/
```

Program is also expanded.

```
    Programs/
      Aliens/
        LuaRocks/
        RubyGems/
      Standard/
      Plugins/
```