CLI,shell, terminal - Interacting with the system without a GUI.

LINUX       @  COMMANDLINE-INTRO  :   ~       $
[username]  @  [computername]     : [path] [user]
Means-Logged in as linux, interacting with commandline-intro, ~ is user's home directory, the last character showcases the user priviledge, $ -> standard user, # -> root user

CLI allows users to perform tasks with speed and flexibility. One might need to navigate through multiple menus to perform a task on GUI, wheras CLI can do it with a single command.

Sometimes, a command might need additional options to perform the task required. These options (also called parameters or flags) change how the command works.
For example, if you wanted more than just the simple list ls provides, you could add parameters to the ls command to change how the command executes.
Adding the parameters -la to your ls command will run the same “list directory contents” command but now show all files, including some detail on each, outputting this in a formatted list.

**Commands overview**
    ls: list files in your current directory
    ls -la: list all files in your current directory in longlist format, including hidden files
    man [command]: display the manual pages (if available) for a given command
    mkdir [directory-name]: create a new directory under a specified name
    mv [file] [newname]: rename a file to a new name
    mv [file] ..: move a file up a directory
    cp [file] [file_copy]: create a copy of an original file
    rm [file]: permanently remove a file
    rm -r [directory]: permanently remove a directory and all of its contents
    cd ../: move one directory up the file system from your current directory

**File Permissions in LINUX**
    Access to every file on Linux is controlled using file permissions. These permissions control who can perform certain actions on files on the Linux file system and are broken down into:
        Read
        Write
        Execute
    For example, a user with read and execute permissions on a file would be able to read the file as well as execute it; however, this user would not be able to save any edits they make to the file, as they do not have write permissions.

    Reading permissions
    When running the command ls -la, you're presented with a list of files in your current directory. One of the characteristics displayed in this list is the permissions of a file, expressed as a set of 10 characters. For example, refer to the image 1.
    Numerical notation
        0 ---
        1 --x
        2 -w-
        3 -wx
        4 r--
        5 r-x
        6 rw-
        7 rwx
        For example, given the numerical representation 754, you can convert each digit into the relevant file permission. 7 represents rwx, 5 represents r-x, and 4 represents r--. So you know:
            The owner of the file has read, write, and execute permissions (7)
            The group members have read and execute permissions (5)
            Everyone else has only read permissions (4)
    
    Setting permissions
    A user with write permissions on a file can change its permissions to enable or restrict access. Typically, the chmod command is used to update the permissions of a file or folder. The chmod command can change the permissions of a file based on the parameters you specify. 
    