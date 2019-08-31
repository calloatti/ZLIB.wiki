# Creating a zip file:

## _zipopen()

This function creates a temporary cursor that will be used by zipaddfile, zipaddblob and zipclose

***

## _zipaddfile(psfilepath, [pzfilepath], [pfilecomment], [pfiletime])

**psfilepath**: full path of the file to add to the zip file
**pzfilepath**: path of the file inside the zip file
**pfilecomment**: file comment
**pfiletime**: file datetime to be stored in the zip file

**pzfilepath** is the path of the file insize the zip file. This can be an arbitrary path, or a partial path relative to the full file path on disk.

For example if you have a file in a folder "c:\folderA\subfolderB\data\filename1.txt", and you want to store the file on the root of the zip file, then **pzfilepath** will be "filename1.txt"

If you want to store the file in the zip in a "data" folder, then **pzfilepath** will be "data\filename1.txt"

To make it easier to get a file path relative to a base path, you can use the function **_zipgetzfilepath** that removes a base path from a full path.

**pfilecomment** is optional

**pfiletime** is optional, if no datetime is provided, the actual last modified time of the file will be used.

***

## _zipaddblob(pblobdata, pzfilepath, [pfilecomment], [pfiletime])

Simmilar to **_zipaddfile** but to save arbitrary strings to a file in the zip file.

***

