# The Opinionated Hierarchy

**2012-12-17**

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

We need to give the same consideration to `Depot`, `Desktop`, `Files`, `Media` and `Settings`. These are all the files on today's FHS-based systems that would be kept in `home` (for the most part). For lack of a better term, for the moment we will just call this `Data`. This leaves with the layout:

```
  /Data/
    Depot/
    Desktop/
    Files/
    Media/
    Settings/
  /Programs/
  /System/
  /Variable/
    Temporary/
```

I do not like the term `Data` because `Variable` is also a kind of data. Perhaps that indicates `Variable` should also be under `Data`, although that is clearly at odds with the original GoboLinux hierarchy which had `Variable` under `System`. Yet, I also do not like the term `Variable` as a root directory because it, like `Data`, is so generic. Clearly there are some additional details to be considered here.

So instead  of `Data` lets use the term `Content`. I did not simply jump to this term at the start because I want to point out the relation to `Variable` I mentioned in the previous paragraph. With `Data` renamed to `Content`, it also makes sense to rename `Files` to `Personal` and `Media` to `Consumer`. These are more specific terms and make the intent of the file paths much more evident.

```
  /Content/
    Depot/
    Desktop/
    Personal/
    Consumer/
    Settings/
  /Programs/
  /System/
  /Variable/
    Temporary/
```

At this point, we might wonder about the division of `Programs` from `Content` considering that our original observations would have asked, "are not Programs a type of Content?" But this should not be confused with the fact that they are separate only for the sake of optimal partitioning --it is a common and even a recommended partitioning. And recall that under `Programs` and each of the sub-directories of `Content` are `Share` and `Users`. That's the actual achievement of our initial observations.

Returning now to question of Variable, I think the missing consideration is that it can hold both user saved data, such as game scores, and more ephemeral system related files such as logs. Clearly these are very different things and need separation. So I propose that we add `Saves` to `Content`.

```
  /Content/
    Depot/
    Desktop/
    Personal/
    Consumer/
    Saves/
    Settings/
  /Programs/
  /System/
  /Variable/
    Temporary/
```

Perhaps there is a better name than `Saves`, but it will at least do for now.

Things are starting to shape up! Not quite there yet but we are getting close.