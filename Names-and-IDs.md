Every branch in a command store has a unique identifier in the form of a GUID. This is what is stored in the metadata for the branch (the AC file). The overall store also has an ID that matches the ID of the root branch.

Any reference to a branch that is stored in command data files will make use of this ID.

Branches also have a user-perceived name, which matches the name of the folder that contains the AC file. When we created a store called 'hello', it created a root branch also called 'hello'. This is represented by a new folder called 'hello'. 

Command data files will never contain a reference to the user-perceived branch name. This means that you are free to rename the folder names if you want to.

```
   C:\Alt> rename hello origin
   C:\Alt> altcmd origin
   Opened origin (current branch is origin)
   [1]>
   
```

<p align="right">
 <a href="https://github.com/steve-stanton/AltCmdStore/wiki/Add-some-stuff">Next</a>
</p>
