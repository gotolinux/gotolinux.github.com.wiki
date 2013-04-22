# Refinements to the File System

## Media vs Files

The intention of the `Media` directory is to hold media files such as movies and music --files that are generally not personal but rather purchased content. It is a nice division to have in the organization of ones files but there are at least two problems with it. First, the name "media" isn't clear enough as it does not immediately convey the intent of its use. Second, it may be too arbitrary a division since there is no way to enforce the type of files the location contains. On the first count, a more suitable name might be `Content` or `Library`. On the second, we might just remove this directory altogether and just have `Files`.

## No Depot

The original intention of the `Depot` directory is to act as hold for *unsorted* files --files that the system administrator has no to specific place for or just odd files that are not intended to be kept long. It seems liked a good idea at first for every user to have such a location, but in retrospect it is probably not necessary. A user can have a sub-directory in Files to serve this purpose just as easily, as there is no real needs to have a designated location for such files. 

## Implicit Users and Groups

Another distinction made in our current file hierarchy is to divide users and groups into separate sub-directories. This is advantageous on account that is clearly divides users from groups, however it is a distinction that might not be strictly necessary. It probably not a good idea to name a group and a user the same regardless, and in a sense a group could be thought of as the administrators user account for that group. So instead of the sub-hierarchy with `Share`, `Users` and `Groups`, we would simply have the user and group directories together and `Share` would simply become another group to which all users automatically belong. 

    Files/
      Share/
      joe/
      pete/
      ACMEinc/

This would work just as well and save us a level of indirection. But on the downside, a modern Linux system tends to have many groups that are only relevant to system needs. Consider the list on a typical Ubuntu system:

    daemon bin sys sync games man lp mail news uucp proxy www-data
    backup list irc gnats nobody libuuid syslog klog hplip avahi-autoipd
    gdm pulse saned messagebus polkituser avahi haldaemon chipcard
    speech-dispatcher couchdb kernoops usbmux festival rtkit gmom
    kdm lightdm colord whoopsie

When taking these into consideration the most organizational approach would be to create a separate sub-directory, e.g. `Controls`, which would house directories of this special type of group.

    Files/
      Share/
      Users/
      Groups/
      Controls/

Of course most of these do not really require any directories. The home directories assigned to them are either non-existent or point to a logging directory within `var`. So this respect it may not be of any significant value to make such a strict division in any case.

If we are able to identify which directories are which, for example, by sorting order or color coding in a command line listing then it is really not such a bother. The simplicity of a single layer outweighs the benefits of strict divisions.



