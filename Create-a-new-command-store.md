You create a new command store using the AltCmd console application:

````
C:\> mkdir Alt
C:\> cd Alt
C:\Alt> altcmd init hello

````
By default, the init command will create a FileStore, which is just a folder on your local filesystem. The name you provide to init is the name of the folder, so the above creates C:\Alt\hello. Inside that folder you will find 3 files:

## 0.json
0.json holds a description of the init command that you just ran

````
{
  "CmdName": "ICreateStore",
  "Sequence": 0,
  "CreatedAt": "2019-09-04T18:48:28.2691053Z",
  "StoreId": "ab0d2fda-4312-4385-9b8a-feb67d7b4020",
  "Name": "hello",
  "Type": "File"
}
````

## .root
.root holds metadata relating to the overall store

````
{
  "StoreId": "ab0d2fda-4312-4385-9b8a-feb67d7b4020",
  "UpstreamId": "00000000-0000-0000-0000-000000000000",
  "UpstreamLocation": null,
  "PushTimes": null
}
````

## {guid}.ac
A file with the ".ac" file type holds metadata relating to the master branch for the new store. The file name is a GUID that was generated to uniquely identify the branch.

````
{
  "StoreId": "ab0d2fda-4312-4385-9b8a-feb67d7b4020",
  "ParentId": "00000000-0000-0000-0000-000000000000",
  "BranchId": "ab0d2fda-4312-4385-9b8a-feb67d7b4020",
  "CreatedAt": "2019-09-04T18:48:28",
  "CommandCount": 1,
  "CommandDiscount": 0,
  "RefreshCount": 0,
  "RefreshDiscount": 0,
  "LastMerge": {},
  "LastPush": 0
}
````



