# OPENING A FILE
## **FILE *f** 
**f** is a GLOBAL POINTER VARIABLE pointing towards any file. **FILE** defines this variable as file pointer for pointing only a file.


## CREATING A FILE
### `file_pointer_variable = fopen("Address_if_any/File_name.File_extension", "type_of_file_opening");`
For e.g. 
`f = fopen("Virus.txt", "w");`

Here, **f** is file pointer that will store address of the file alloted in later commands
      **fopen** commands open the file stated in _arguments_
      
If _file_ is already on the given place, it is simply opened but if file is absent a new file is created with givem name and extension.

_File_ can be named in first double quotes with address or without address. If file is to be created or opened in other directory file name must be provided with the address.If not just give the file name.

_File_ can be accessed in different modes i.e.
 **w** : Overwrites the data in the file
 **r** : Reads the data from file, cannot edit the file
 **a** : Data is written from last edit place, previous data remains untouched
