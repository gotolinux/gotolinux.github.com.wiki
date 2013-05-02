# New File Hierarchy

GotoLinux's reorganizes the standard file hierarchy to bring the layout into modernity. It achieves this by focusing on three primary goals:

1. Using modern semantics and subdivisions instead of relying on artifacts of a bygone era.
2. Promoting users over operating systems.
3. Giving vendors and software an independent footing.

We will explain these more thoroughly below.

# Users First

The root directory of Goto file hierarchy is quite different from the FHS and all other file system layouts. Rather then starting with divisions of the operating system, Goto starts with the first division that really matters --users and by extension user groups. If are system has but two users, lets name them Joe and Peter, then our root directory, in its simplest form might look like this:

    /common/
    /pete/
    /joe/

