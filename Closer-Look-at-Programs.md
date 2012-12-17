# Closer Look at Programs

**2012-12-18**

Thus far we in our design progression, `Programs` has a layout of:

```
  /Programs/
    Groups/
    Share/
    Users/
```

But what is further down? If we were to follow GoboLinux's design we would find `<Program>/<Version>` entries below these. But I want to take it a bit further to prevent any files from being scattered elsewhere that really belong somewhere under programs.

One of the latest ideas GoboLinux was developing before development froze-up was `System/Aliens`. Many programming languages now have there own packaging system to facilitate ease of use. It is important that these system can be properly supported, so we too will introduce such a location, but under `Programs` instead of `System`.

In addition, some programs control installation of their own plug-ins. To facilitate these we also need to add a location called `Plugins`.

So Programs might actually look like this, noting that the `Standard` directory is the location of packages managed by the operating system itself.

```
    Programs/
      Groups/
        bobinc/
          Alien/
            LuaRocks/
            RubyGems/
          Standard/
          Plugins/ 
      Share/
        Alien/
          LuaRocks/
          RubyGems/
        Standard/
        Plugins/ 
      Users/
        bob/
          Alien/
            LuaRocks/
            RubyGems/
          Standard/
          Plugins/ 
```

However, this layout looks inconsistent with the layout of our root directory structure. If we were following the idea of types higher-up and groups and users at the bottom, then our layout would be inverted.

```
    Programs/
      Aliens/
        LuaRocks/
          Groups/
          Share/
          Users/
        RubyGems/
          Groups/
          Share/
          Users/
      Standard/
        Groups/
        Share/
        Users/  
      Plugins/ 
        Groups/
        Share/
        Users/
```

At this point I am not sure which is the best approach, or if some hybrid of the two makes sense. I will point out that `Aliens` could be removed and just have it's sub-directories at the same level as `Standard` and `Plugins`. We will also have to consider how other programs will handle this layout. Can, for example, the Chrome web browser be configured to handle these per-user locations?

We will have to revisit this question later to finalize the design. Perhaps further investigation in other areas will shine some light on this.

