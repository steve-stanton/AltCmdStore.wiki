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

The .root file holds a new ID for the new store, as well as the location of the origin. Open the new store using altcmd to see what you have.

```
   C:\Alt> altcmd steve
   Opened steve (current branch is steve)
   ^[5]> ls
   
   0 commands in 0 local branches
   9 commands in 2 remote branches (not listed)
```

You may well think that the clone is quite empty, but that is because the ls command (branch --list) only lists local branches by default. But the command counts do suggest that remote branches are in fact present. When you are working with a clone, two branch listing options are relevant:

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

You can identify upstream branches because their branch path is displayed with a leading ^ character. Upstream branches are read-only. You can browse the content of any remote branch by switching to them with a cd (checkout) command. But you cannot change them. To make changes, you need to branch from a remote.

```
   ^[5]> mkdir more
   Created /steve/more
   ^[5]> cd more
   more[1]> name butch
   more[2]> ls -a
     ^/steve
   *  /steve/more (ahead of parent by 1)
     ^/steve/order51
	 
   2 commands in 1 local branch
   9 commands in 2 remote branches
   
```

Having added the extra name in the local branch, suppose you want to merge it into the parent. That is easily done if the parent is also a local branch. But it won't work here:

```
   more[2]> cd ..
   ^[5]> merge more
   You are currently on a remote branch (use the push command instead)
   ^[5]>
```

Altcmd will only let you modify local branches. And the merge command shown here is attempting to modify a remote. To get the extra name into the parent, you have to first transfer it back to the origin using the push command.


## Auto-Branching

When working with a clone, you can also get atlcmd to automatically branch when necessary. Suppose you want to append an extra name to remote branch ^/steve/order51. Rather than having to first branch to a new child branch, you can just do it:

```
   ^order51[6]> name cupid
   Created (and switched to) /steve/order51/+
   order51/+[2]> ls
     ^/steve
	  /steve/more
	 ^/steve/order51
   *  /steve/order51/+ (ahead of parent by 1)
   
   3 commands in 2 local branches
   9 commands in 2 remote branches
```

When you attempt to append a command to a remote branch, altcmd will automatically create a new local branch called + and write the command data there.

