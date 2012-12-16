# First Consideration of the File Hierarchy

**2012-12-14**

GotoLinux is inheriting the basic layout of GoboLinux but I want to ensure that it fully fits the needs of times, and modify if necessary. This comes up because a modern system is more likely to have an SSD to serve up non-volatile files quickly, while still relying on a trusty HDD for long term volatile storage.

The current GoboLinux file hierarchy is as follows:

```
  /Depot/
  /Files/
    Codecs/
    Documentation/
    Fonts/
    Plugins/
    Compile/
  /Mount
  /Programs
  /System/
    Links/
      Environment/
      Executables/
      Headers/
      Libraries/
      Manuals/
        info
        man{1-9}/
      Shared/
      Tasks/
    Settings/
      BootScripts/
    Variable/
      tmp/
    Kernel/
      Boot/
      Devices/
      Modules/
      Objects/
      Status/
  /Users
```

I point out that there seems to be no equivalent to the FHS `srv/` folder. And I wonder where that should exactly fit into the this design. For now I will simply assume an additional `/Serve` directory.

For use with an SSD, it seems most prudent to divide the hierarchy up between *rarely volatile*, *volatile* and *always volatile*. The later can be further divided into persistent and temporary. Mapping the GoboLinux layout to these divisions we get partition tables as follows:

```
  RAM (tmpfs)
    1 /System/Variable/tmp

  SSD
    1 /Kernel/Boot
    2 /

  HDD
    1 /Users, /Serve and /Depot
    2 /System/Variable
    3 swap
```

Right off that bat we have an issue with primary HHD partition, since three different top-level directories are all vying for the same mount point. It would be inelegant to create a separate fixed size partitions for each of these. Clearly we need to devise a new top-level directory under which the rest of these reside. Something like:

```
  /Data/
    Users/
    Serve/
    Depot/
```

You may have also wondered about the partition for `/Kernel/Boot`. While not necessary, I have often heard that it is a wise precaution to have these files on their own partition. Which brings us to another point. Notice that three partitions are mounted *sub-directories*: `/Kernel/Boot`, `/System/Variable` and `/System/Variable/tmp`. Perhaps that's an indication that these locations should actually be "topside". Might we instead move them up to make `/Boot` and `/Variable`? Mounting sub-directories is perfectly doable though, so it isn't necessary go this far. But it's worth some consideration.

One detraction I have with this layout is that `/Files` straddles the fence between volatile and non-volatile. Clearly the contents are generally associated to the contents of `Programs` and they won't often change. But multiple programs may share these resources which is why they are separated. So most of the contents are non-volatile, yet `Compile` can be rather volatile as compilation of programs often creates many temporary files. So `Compile`, at least, should be moved, but we might instead opt to move the entire `Files` tree to `Data`.

Clearly this are still some details here still to be worked out. I &heart; what GoboLinux has done with the file hierarchy, but I think there may yet be room for improvement.