Altcmd does not currently implement "real" clones that exist on remote machines. But, to provide a proof of concept, it does let you create a clone on the same machine as the origin.

You create a clone from the Windows command line (you cannot do it from within an altcmd session).


```
   C:\Alt> altcmd clone origin steve
   Creating C:\Alt\steve
   Cloning from origin
   C:\Alt>
```

This clone command creates a folder that sits alongside the original store, then copies over all the files. The only difference is that the new store contains a new .root file.

```
{
  "StoreId": "c4caf414-e8cc-4bb9-a06a-bc05c149d06c",
  "UpstreamId": "ab0d2fda-4312-4385-9b8a-feb67d7b4020",
  "UpstreamLocation": "C:\\Alt\\origin",
  "PushTimes": null
}
```

The .root file holds a new ID for the new store, as well as the location of the origin. Open the new store to see what you have.

```
   C:\Alt> altcmd steve
   Opened steve (current branch is steve)
   ^[5]> ls
   
   0 commands in 0 local branches
   9 commands in 2 remote branches (not listed)
```

You may well think that the clone is quite empty, but that is because the ls command (branch --list) only lists local branches by default. But the output does suggest that remote branches are in fact present. When you are working with a clone, two branch listing options are relevant:

 * **--remotes** lists only the remote branches
 * **--all** lists both the remote and local branches
 
When you repeat things with --all, you get the complete picture.

```
   ^[5]> ls --all
   * ^/steve
     ^/steve/order51
	 
   0 commands in 0 local branches
   9 commands in 2 remote branches
   
```
 
At this stage, the only branches you have are remote branches that have been imported from the origin. The ^/steve branch is exactly the same as the /origin branch in the upstream store (except for a name change, which arises because the command data is now present in another folder that has a different name).

You can identify upstream branches because their branch path is displayed with a leading ^ character. Upstream branches are read-only. You can browse the content of any remote branch by switching to them with a cd (checkout) command. However, you cannot change them. To make changes, you need to branch from a remote.

```
   ^[5]> branch more
   Created /steve/more
   ^[5]> ls -a
   * ^/steve
      /steve/more
	 ^/steve/order51
	 
   1 command in 1 local branch
   9 commands in 2 remote branches
   
```

To continue...



