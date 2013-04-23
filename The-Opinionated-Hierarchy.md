# The Opinionated Hierarchy

**2012-12-17**

I am not one to usually support opinionated designs. Too often the hit walls and then become hobbled. But in the case of the a file hierarchy system, there obviously has to be some order. Otherwise no program or user could reliably interact with one another.

Per the last blog post on rethinking the file hierarchy, we have come somewhat full circle and arrived at the following layout:

```
  /Depot/
  /Desktop/
  /Files/
  /Media/
  /Programs/
  /Settings/
  /System/
  /Variable/
  /Temporary/
```

And each of these, with the exception of System, has the same substructure of `Share` and `Users`. This is a great and innovative start. Let's now consider some additional aspects of what a good file hierarchy must entail.


### Partitioning

One important aspect of file hierarchy design that this doesn't take into account is partitioning. It is important to be able to partition a system optimally, especially today when dual storage SSD+HDD style systems are becoming common. But rather then try to arbitrarily predetermine partition groupings of these root directories, we can offer a configurable solution by adding an *optional* path call `Partitions`. With `Partitions` a systems administrator can partition the root paths as needed.

```
  /Partitions/
    SSD/
      Programs/
      System/
    HDD/
      Depot/
      Desktop/
      Files/
      Media/
      Settings/
      Variable/
    RAM/
      Temporary/
```

Then the root directories a simply symbolic links to the physical locations:

```
  /Depot     ->  /Partitions/HDD/Depot
  /Desktop   ->  /Partitions/HDD/Desktop
  /Files     ->  /Partitions/HDD/Files
  /Media     ->  /Partitions/HDD/Media
  /Programs  ->  /Partitions/SSD/Programs
  /Settings  ->  /Partitions/HDD/Settings
  /System    ->  /Partitions/SSD/System
  /Variable  ->  /Partitions/HDD/Variable
  /Temporary ->  /Partitions/RAM/Temporary
```

### Groups

Under each of our root directories is a standard division between `Share` and `Users`. The first is shared by all, the later contains a directory for each individual user. But what if need something in between? What if a certain *group* of users need to share files, of which other users should not be privy? For this we will introduce a new section called `Groups`. e.g.

```
  /Files/
    Share/
    Users/
    Groups/      
```

`Groups`, like `Users` contains arbitrarily named paths, each representing some "walled-off" set of files. But these files do not belong to a specific user, but are intended to be shared by specific sets of users. A good use case for this are company files.


### System vs. User Variables

One variance with the original GoboLinux hierarchy that our design seems to be at odds with is the location of `Variable` at root instead of under `System`. I think the missing consideration here is that `Variable` can hold both user saved data, such as game scores, and more ephemeral system related files such as logs. There are very different things and it is tempting to separate them. Indeed where under `Variable` will these system logs reside since currently its sub-directories are `Share` and `Users`. When it comes to things like system logs, it makes some sense for them to belong the administrators files. So under `Users/root` might be a good choice. But that may be too restrictive. 

We might instead use a group location like `Groups/admin`, then any user who belongs to the `admin` group can access these system variables. Another possibility is to add a `System` location along side `Share`, `Users` and `Groups`, which gives a good specific location for variable system files to reside. Of course, this `System` location wouldn't make as much sense for locations like `Desktop` or `Media`, but it could be useful under `Programs` as a place for the Kernel image and other system start-up programs. This would be a clear place for `Systems/Boot` to link, for instance. I am not sure which is best. Or perhaps both approaches have a place. Something for further consideration.


### Desktop Shortcuts

We haven't yet mentioned what is probably the biggest draw back of this design --the fact that all the different directories are spread out  and not under a single users directory. This means it's a pain to navigate for the average user because they'd have to move all the way to the root directory and back down again to their own directory when switching between different primary locations. For example, when navigating from `Files` to `Media`.

We have a solution for this problem however in the form of Desktop shortcuts. In fact that is really the whole point of the Desktop --to provide shortcuts to all the things the user would be interested. Right off the bat we know what some of those are so by default a users `Desktop` folder would look like this:

```
  \Desktop\
    Users\
      bob\
        Depot     -> \Depot\Users\bob\
        Files     -> \Files\Users\bob\
        Media     -> \Media\Users\bob\
        Settings  -> \Settings\Users\bob\
```

Links for the other locations (`Programs`, `Variable` and `Temporary`) could also be added, but they would probably only be of interest to power users.
