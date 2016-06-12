# Storage module

## Introduction
The <b>Storages</b> module provides a set of storage services allowing an application
to store data files, documents, images in a persistent area.  The persistent store can
be on a file system, in the database or provided by a remote service such as
Amazon Simple Storage Service.

## Creating a storage
A data in the storage is represented by a `Storage_Ref` instance.  The data itself
can be physically stored in a file system (`FILE` mode), in the database (`DATABASE`
mode) or on a remote server (`URL` mode).  To put a file in the storage space, first create
the storage object instance:

```
Data : AWA.Storages.Models.Storage_Ref;
```

Then setup the storage mode that you want.  The storage service uses this information
to save the data in a file, in the database or in a remote service (in the future).
To save a file in the store, we can use the `Save` operation of the storage service.
It will read the file and put in in the corresponding persistent store (the database
in this example).

```
Service.Save (Into => Data, Path => Path_To_The_File,
              Storage => AWA.Storages.Models.DATABASE);
```

Upon successful completion, the storage instance `Data` will be allocated a unique
identifier that can be retrieved by `Get_Id` or `Get_Key`.

## Getting the data
Several operations are defined to retrieve the data.  Each of them has been designed
to optimize the retrieval and

  * The data can be retrieved in a local file. This mode is useful if an external program must be launched and be able to read the file.  If the storage mode of the data is `FILE`, the path of the file on the storage file system is used.  For other storage modes, the file is saved in a temporary file.  In that case the `Store_Local` database table is used to track such locally saved data.

  * The data can be returned as a stream. When the application has to read the data, opening a read stream connection is the most efficient mechanism.

### Local file
To access the data by using a local file, we must define a local storage reference:

```
Data : AWA.Storages.Models.Store_Local_Ref;
```

and use the `Load` operation with the storage identifier.  When loading locally we
also indicate whether the file will be read or written.  A file that is in `READ` mode
can be shared by several tasks or processes.  A file that is in `WRITE` mode will have
a specific copy for the caller.  An optional expiration parameter indicate when the
local file representation can expire.

```
Service.Load (From => Id, Into => Data, Mode => READ, Expire => ONE_DAY);
```

Once the load operation succeeded, the data is stored on the file system and
the local path is obtained by using the `Get_Path` operation:

```
Path : constant String := Data.Get_Path;
```

## Storage Module
The <tt>Storage_Module</tt> type represents the storage module.  An instance of the storage
module must be declared and registered when the application is created and initialized.
The storage module is associated with the storage service which provides and implements
the storage management operations.
## Storage Service
The <tt>Storage_Service</tt> provides the operations to access and use the persisent storage.
It controls the permissions that grant access to the service for users.

Other modules can be notified of storage changes by registering a listener
on the storage module.

## Store Service
The `AWA.Storages.Stores` package defines the interface that a store must implement to
be able to save and retrieve a data content.  The store can be a file system, a database
or a remote store service.

### Database store
The `AWA.Storages.Stores.Databases` store uses the database to save a data content.
The data is saved in a specific table in a database blob column.
The database store uses another store service to temporarily save the data content
in a local file when the application needs a file access to the data.
### File System store
The `AWA.Storages.Stores.Files` store uses the file system to save a data content.
Files are stored in a directory tree whose path is created from the workspace identifier
and the storage identifier.  The layout is such that files belonged to a given workspace
are stored in the same directory sub-tree.

The root directory of the file system store is configured through the
<b>storage_root</b> and <b>tmp_storage_root</b> configuration properties.

## Ada Beans
<table width="100%">
<tr>
<th width="30%" align="left">Name</th>
<th width="70%" align="left">Description</th>
</tr>
<tr>
<td>storageFolder</td>
<td>This bean allows to create a storage folder.</td>
</tr>
<tr>
<td>uploadFile</td>
<td>This bean allows to upload a new file in the storage space.</td>
</tr>
<tr>
<td>folderList</td>
<td>This bean gives the list of storage folders in the workspace.</td>
</tr>
<tr>
<td>storageList</td>
<td>This bean gives the list of storage files associated with a given folder.</td>
</tr>
</table><h3>Permissions</h3><table width="100%">
<tr>
<th width="20%" align="left">Name</th>
<th width="10%" align="left">Name</th>
<th width="70%" align="left">Description</th>
</tr>
<tr>
<td>folder-create</td>
<td>awa_workspace</td>
<td></td>
</tr>
<tr>
<td>storage-create</td>
<td>awa_workspace</td>
<td></td>
</tr>
<tr>
<td>storage-delete</td>
<td>awa_workspace</td>
<td></td>
</tr>
</table><h3>Configuration</h3><table width="100%">
<tr>
<th width="30%" align="left">Name</th>
<th width="70%" align="left">Description</th>
</tr>
<tr>
<td>storages.rootdir</td>
<td></td>
</tr>
<tr>
<td></td>
<td><tt>storage-root</tt></td>
</tr>
</table>


## Storage Servlet
The <tt>Storage_Servlet</tt> type is the servlet that allows to retrieve the file
content that was uploaded.

## Model
![](images/awa_storage_model.png)

<h4>AWA.Storages.Models.Storage_Info</h4><p>The list of documents for a given folder.</p><table width="100%">
<tr>
<th width="15%" align="left">Type</th>
<th width="15%" align="left">Ada</th>
<th width="20%" align="left">Name</th>
<th width="50%" align="left">Description</th>
</tr>
<tr>
<td></td>
<td>Identifier</td>
<td>id</td>
<td>the storage identifier.</td>
</tr>
<tr>
<td></td>
<td>String</td>
<td>name</td>
<td>the file name.</td>
</tr>
<tr>
<td></td>
<td>Date</td>
<td>create_date</td>
<td>the file creation date.</td>
</tr>
<tr>
<td></td>
<td>String</td>
<td>uri</td>
<td>the file storage URI.</td>
</tr>
<tr>
<td></td>
<td>AWA.Storages.Models.Storage_Type</td>
<td>storage</td>
<td>the file storage URI.</td>
</tr>
<tr>
<td></td>
<td>String</td>
<td>mime_type</td>
<td>the file mime type.</td>
</tr>
<tr>
<td></td>
<td>Integer</td>
<td>file_size</td>
<td>the file size.</td>
</tr>
<tr>
<td></td>
<td>Boolean</td>
<td>is_public</td>
<td>whether the document is public or not.</td>
</tr>
<tr>
<td></td>
<td>String</td>
<td>user_name</td>
<td>the user name who uploaded the document.</td>
</tr>
</table>



<h4>AWA.Storages.Models.Folder_Info</h4><p>The list of folders.</p><table width="100%">
<tr>
<th width="15%" align="left">Type</th>
<th width="15%" align="left">Ada</th>
<th width="20%" align="left">Name</th>
<th width="50%" align="left">Description</th>
</tr>
<tr>
<td></td>
<td>Identifier</td>
<td>id</td>
<td>the folder identifier.</td>
</tr>
<tr>
<td></td>
<td>String</td>
<td>name</td>
<td>the folder name.</td>
</tr>
<tr>
<td></td>
<td>Date</td>
<td>create_date</td>
<td>the blog creation date.</td>
</tr>
</table>





----
[Generated by Dynamo](https://github.com/stcarrez/dynamo) from *awa-storages.ads*
