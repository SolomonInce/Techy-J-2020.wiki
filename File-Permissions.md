# File Permissions
File permissions on linux are pretty straight forward. I am going to break down the syntax, then go into the ways to edit the syntax.

Linux has three file permissions:

r - read  
w - write  
x - execute  

Linux will display these permissions in sets of three with a leading character determining if the file is a directory or not. It will look as follows.

(d)(rwx)(rwx)(rwx)

The first 'd' is to note whether file or directory.

The first set is the user set. These permissions apply to the owner of the file or directory.

The second set is the group set. These permissions apply to all people in the group(s) assigned to the file or directory.

The third set is the other set. These permissions apply for everyone else who isn't explicitly listed.

If a letter is replaced by a '-' it denotes that that section lacks that permission.


***
## Commands

useradd - adds user

groupadd - adds group

usermod - modifies the user

chmod - modfies the permissions of a file

The most important of these being 'chmod' which can be used in the following manner.

chmod o-rw /home/your_file.txt

The 'o' denotes that you want to edit permissions for group 'other'. The '-' means to remove following permissions. The 'rw' means that you want to change read/write permissions. Lastly, the file location is the location of the file or directory that you want to change.