# Objectroot

2013-04-30

## Where We Are At

After considerable deliberation a fairly clear file hierarchy had taken shape. The root level would simply be composed of a collection of user/groups and the single `system` directory, all of which were essentially the same.

    User1/
      Data
      Desktop
      Files
      Library
      Programs
      Settings
    System/
      ... same as user ...

Where `Data` is similar to `var`, `Files` to `home` and Settings to `etc`. The `Programs` directory contained software organized like the GoboLinux directory of the same name. In the case of a user it was personal software (like Rootless), for `System` software to be used by all. And `Library` is like `usr`, but contains mostly symlinks back to `Programs` and is broken into categorical directories with more human readable names like `Commands`, `Fonts`, `APIs`, etc. The `Desktop` directory is simply a place for the user to link into other directories or files for convenient access, whereas for `System`, it would be renamed to `Mount`.

## Along Comes Objectroot

Then two days ago I came across [objectroot](http://objectroot.org). This well considered alternate file hierarchy raises some new questions and perspectives that need to be considered for any modern operating system. 

In particular it raises the point that a single computer doesn't have to run just one operating system. It can dual boot, run multiple operating systems virtually or network with a cluster of other systems. So then should there only be one `System`, what objectroot calls *hosts*? Good question.

Likewise, objectroot envisions the separation of vendors, which it calls *org*, independent of hosts. While I think that the org layout is its weakest case, for reasons I will explain in a moment, it nonetheless is a valuable consideration.

Injecting objectroot concepts into out own designs immediately presents into a the issue of compiled program host support. That is to say, if user1 has a personal program installed in there Programs directory then it will likely have to be compiled against the host in use. If the user switches to a different host, say via a reboot or via a virtual machine then a different build of the software may be required. It is in this respect that I do not think objectroot takes careful enough account.

For objectroot, no user would have personal software, rather all software is stored under a `org/*publisher*/` directory. Personal access comes only via links to this location, rather then via the common user-group directory which gives access to all users.

    hosts/
      host1
      host2
    org/
      org1
        ... programs go here ...
      org2
    users/
      user1
      user2

But since programs still may require compilation on a per-host bases, for reasons like architecture (i386 vs ARM) and compilation options, then does it really make sense to have software located outside of the a hosts hierarchy? Well, it does make good sense in some cases, such as clusters where all the hosts are identical. Yet to handle things precisely, rather then simply segregating software builds by host names, they need to be segregated by all build parameters. As it so happens this has already been though out, at least in part, by the [Nix](http://nix.org) package manager.

Bringing it all together we have a new toplevel layout consisting of hosts, vendors, users and groups. As before we could simply have these different entities at the toplevel, or they could be subdivides to separate directories. I believe the question of which structure to use mostly depends on whether users should be allowed to also be groups and vice-versa and whether users and groups can also be vendors. While enticingly polymorphic and more reflective of reality, perhaps that makes things more complex then they need to be, and bit messier too. Consider having 100+ vendor directories in the root directory.

We must also ask how `Library` fits into this design. Since Library is intended to be an index of files, in particularly those under Programs, then it stands to reason that in this case Library must be a directory in each org. That works to an extent, but means Library can't be used to also index the contents of a users `Files` --a possibility in the original design. Nor can there a Library per-user that selects only certain software and not others. The only way around that would be an ugly hierarchy under the user directory of `Library/host1/`, `Library/host2/`, etc.

## Taking a Step Back

But lets take a step back for a moment and ask ourselves if these division really make the most practical sense. Are we making things more complicated than needed. Is there perhaps a simpler way? The classic approach used to this day is to think in terms of the host first, under which one finds installed software and recognized users and groups. It rare to see things like shared `usr` directories, which only occur in very special circumstances.

But how now do we address objectroot's point of multiple OSs per host and per user? Might we instead turn the whole design on its head and this say what is primary is not the host, but rather the user? Lets consider that. Lets make the user primary and under the users directory we can find a variety of hosts, and under each host then vendors with there softwares. We would end up with something like:

    user1/
      Data
      Desktop
      Files
      Hosts/
        host1/
          Data
          Desktop
          Library
          Programs/
            vendor1/
            ...
          Settings
        host2/
          Data
          Desktop
          Library
          Programs/
            vendor1/
              ...
          Settings
      Library
      Settings
    user2/
      ... same as user1 ...

What is interesting about this is the duplication of most of our original directories. One per-user only and another per-user-and-host. This reminds of the Zope concept of acquisition. The lower directory takes precedence but inherits the contents for the above directory above it with the same name. An important limitation here, the user-only Library directory can not contain a link to anything in hosts.

The most obvious downside of this approach is that each user will have duplicate hosts and software installs. I mean crazily so, right? Because there will be an operating system installed for each user! But it's not quite that problematic because we can bring in groups to which different users can belong and thus have access to a share set of hosts. Now the only redundancy is in the software installs for each host --something we are already used too.

The most difficult aspect of supporting something like would be requiring a user to log in before the operating system is booted. That would require either some BIOS hackery or at least a mini initialization host that can pass off complete control of the system to another host.

## Where Does That Leave Us

So we arrive at an interesting cross-roads. We can handle to advent of multi-host systems in two different ways. One of which separates programs into entities in a fashion independent of host and user. The other simple inverts the priority of host over user.

