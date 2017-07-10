# Navigating the Filesystem

## Navigating

`cd`
Returns the working directory to the home directory

`cd /path/to/file`
Sets the working directory to the directory: /path/to/file

`cd..`
Sets the working directory to one level higher in the folder structure if any

## Listing the content of the current folder

    ls
List every non hidden file and folders in the current folder. The text colors are referring to the type of the content:
* Blue: Directory
* Red:  Archive
* Green: Executable
* For more information on the rest of the colors check the manual (man dir_colors)

`ls -a` 
Lists every file and directory in the current working directory (hidden files starting with . will be shown too)

## Moving and copying files and folders

`mv whatToMove /where/to/move/it`
Moves the file to a new directory

`cp whatToCopy /where/to/copy/it`
Copies the file to a new directory

## Making and deleting directories

`mkdir newFolder`
Makes a folder relative to the current working directory

`mkdir /path/to/NewFolder`
Makes a folder with specific path

`rmdir folderToDelete`
Removes empty directories

`rmdir -f folderToDelete`
Removes the folder and its content