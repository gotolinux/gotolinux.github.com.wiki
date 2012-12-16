# The Opinionated Hierarchy

I am not one to usually support opinionated designs. Too often the hit walls and then become hobbled. But in the case of the a file hierarchy system, there obviously has to be some order. Otherwise no program or user could reliable interact with one another.

Per the last blog post on rethinking the file hierarchy, we came somewhat full circle and arrived at the following layout:

```
  /Depot/
  /Desktop/
  /Files/
  /Media/
  /Programs/
  /Settings/
  /System/
  /Variable/
    Temporary/
```

One adjustment that you can see that I have already made is to move "Temporary" under "Variable". Many systems are generally setup to store both of these to a single partition. To ensure the most flexibility in that regard it is best to have a single point of entry. Sub-directories can be mounted just as well, so no harm done to those who wish to have two separate partitions.

As it turns out, we need to give the same consideration to `Depot`, `Desktop`, `Files`, `Media` and 


Program is also expanded.

```
    Programs/
      Share/
        Aliens/
          LuaRocks/
          RubyGems/
        Standard/
        Plugins/

```