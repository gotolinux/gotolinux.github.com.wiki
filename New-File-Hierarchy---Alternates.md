# Two Possible Hierarchies

## FHS++

An approach that offers significant improvements over FHS without radically altering the basic structure and naming scheme. There are the directories that are new or have changed:

    /cmd
    /ctrl
    /data
    /home
    /org
    /tmp
    /usr
    /bin  -> /cmd/all   (/usr/all/bin ?)
    /sbin -> /cmd/root
    /etc  -> /ctrl/all

In this scenario, `usr` becomes the equivalent of Gobolinux's `Links` and `Index` directories. It house symlinks to the files in `org`. Where `org` is the location of programs subdivide into vendors. (The name `org` comes from [objectroot](http://objectroot.org), perhaps it should be called `pkg`?). A unionfs is used over top of `/usr` when performing installs. The rest of the directories all have the same subdirectory breakdown, e.g.

    /cache/
      all/
      mary/
      tom/
    /ctrl/
      all/
      mary/
      tom/
    /data/
      ...

The exception might be `org`, *if* it is possible to allow users to securely install software into a shared location and still finely control access rights. (Is it?)

<s>We might add a `grp` or `group` directory too, instead of having groups in `home`.</s>

This hierarchy sits well with the current FHS, the addition of `sys`, `dev`, `proc`, and so on, would not stand out in the least, and thus not require the GoboHide kernel patch.

This design might not bring with it the beauty of Gobolinux' design, but it does have all the technical merits.


## Gobo++

This approach takes a radical departure from the FHS, even more so than Gobolinux itself. At first glance it might not even seem technically possible, but (I think) all those issues have been worked out, so take it for what it is. the top-level root directory would look like this:

    all/
    tom/
    mary/
    unit/

Where `unit` holds the files necessary to boot the system. Under each of the others is the layout:

    tom/
      Account/
        Apps/
        Cache/
        Data/
        Index/
        Setup/
      Groups/
      Library/
      ...

In this scenario, each group (e.g. `all`) and user essentially has a Gobolinux Rootless environment under their `Account` directory. We've modernized the directory names a bit, using `Apps` in place of `Programs`, `Setup` in lieu of `.Settings` and `System/Settings` and `Cache` instead of `System/Variable`.

Programs shared system wide are kept in `all/Account/Apps`. 

Tying in the legacy locations, `sys`, `proc` and `dev` would point to places in `unit`. Whereas `etc` and such would generally point to `all/Account`, e.g. `/all/Account/Setup`. And, of course, in this case we need the GoboHide kernel patch.


## Additional Notes

One thing you do not see in either hierarchy is objectroot's `hosts` concept. I have thought about this a lot and while I think the idea has great merit (e.g. imagine having multiple host setups to log into, one for science research, another for general computing, maybe another for web-browsing only, all pre-configured and ready to go), I have yet to figure out how to make it truly work. But that's something that can be revisited at a latter time.


