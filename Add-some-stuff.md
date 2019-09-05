To see what happens when commands are added to a branch, run an altcmd session and use the 'name' command. This is just a command that is provided for doing some basic testing. It lets you enter a name, and that's it.

```
   C:\Alt> altcmd origin
   Opened origin (current branch is origin)
   [1]> name rover
   [2]> name fido
   [3]>
 ```
 
Notice that each time you enter a name, the prompt number increases. This means that additional command data has been written. Here is the command data in 2.json:

```
{
  "CmdName": "NameCmdLine",
  "Sequence": 2,
  "CreatedAt": "2019-09-05T20:04:20.1031502Z",
  "Name": "fido"
}
```

Every command data file contains three properties:

 * **CmdName** is a name that identifies the command. It will usually correspond to a class or interface name, but any sort of identifier could be used.
 
 * **Sequence** is the sequence number of the command (in a FileStore, this will match the number of the command data file). The command that creates a branch is always number 0.
 
 * **CreatedAt** is the time when the command was entered (in UTC).
 
Any additional properties depend on the value for CmdName.
   