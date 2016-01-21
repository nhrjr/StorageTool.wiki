The following image shows the general view of StorageTool.

![General View](https://github.com/nhrjr/StorageTool/blob/master/StorageTool/storagetool_wiki/generalview.png)

Clicking on the "Manage Profiles" Button opens an input field, where you can define the profiles.
You can either input the paths manually, or open a browser selection dialog, to pick your folders.
Don't forget to chose a **unique** profile name.
While in this view, you can change the folders in your selected profile. Be careful, if you change the name, a new profile will be created.

![Profile Input](https://github.com/nhrjr/StorageTool/blob/master/StorageTool/storagetool_wiki/profileinput.png)

The headers of of the tabbed interface, show the following folders:
Source - All Folders in your source folders
Storage - All Folders, which are linked to from the Source folder
Unlinked - All Folders, which are not linked to from the Source folders
Duplicate - All Folders, which exist in both Source and Storage folders

![Headers](https://github.com/nhrjr/StorageTool/blob/master/StorageTool/storagetool_wiki/headers.png)

You can click on either "store", "restore" and "link" buttons in the related views, which will move the associated folders and create the needed ntfs-junctions.
The progress of the operation is shown in the bottom list:

![Progress Bar](https://github.com/nhrjr/StorageTool/blob/master/StorageTool/storagetool_wiki/progress.png)

There you can Pause and Cancel the operation.