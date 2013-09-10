# Two Possible Hierarchies

## FHS++

An approach that offers significant improvements over FHS without radically alternating the current basic structure and naming schemes.

    /ctrl
    /org
    /data
    /usr
    /cache
    /home
    /tmp
    /var -> /cache/all
    /etc -> /ctrl/all

In this scenario, `usr` becomes the equivalent of Gobolinux's `Index` directory. It is a unionfs of the directories in `org`. Where `org` is the location of programs subdivide into vendors. The rest of the directories all have the same subdirectory breakdown, e.g.

    /ctrl/
      all/
      mary/
      tom/
    /data/
      ...

The exception might be `org`, *if* it is possible to allow users to securely install software into a shared location and still control access rights.

We might add a `grp` or `group` directory too, instead of having groups in `home`.

This hierarchy sits well with the current FHS, the addition of `sys`, `dev` and `proc` as well as `mnt` would not stand out in the least, and thus not require the GoboHide kernel patch.


## Gobo++

This approach take a radical departure. At first glance it might not even seem techincally possible, but (I think) all those issues have been worked out, so take it for what it is. the top-level root directory would look like this:

    all/
    tom/
    mary/
    unit/

Where `unit` holds the files necessary to boot the system. Under each of the others is a layout like:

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

In this scenario, each group (e.g. `all`) and user basically has a Gobolinux Rootless environment under their Account directory. We've modernized the directory names a bit, using `Apps` in place of `Programs`, `Setup` in lieu of `.Settings` and `System/Settings` and `Cache` instead of `System/Variable`.

Programs share system wide are kept in `all/Account/Apps`. 

Tying in legacy locations, `sys`, `proc` and `dev` would point to places in `unit`. Whereas `etc` and such would generally point to `all/Account`, e.g. `/all/Account/Setup`.


## Additional Notes

One thing you do not see in either hierarchy is objectroot's `hosts` concept. I have thought about this a lot and while I think the idea has a great deal of merit (imagine having multiple host setups to log into, one for science research, and other for general computing, maybe anther for web-browsing only, all pre-configured and ready to go), I have yet to figure out how to make it truly work. But that's something that can be revisited at a latter time.


