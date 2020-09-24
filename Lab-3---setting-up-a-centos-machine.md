The goal of this lab is to setup a centos 7 machine to connect to the lan and use the local dns server.

# Setting up network stuff
Step 1- nmtui
Step 2- fill out everything. Make sure to switch the IPV4 panel to manual instead of automatic or it won't work. subnet mask needs to be put in / format. 
Step 3- quit
Step 4- systemctl restart network. It may give you an error but ignore that.

# Adding a privileged user
Step 1- adduser *username*
Step 2- passwd *username*. then just enter the password. It needs to be a strong password.
Step 3- usermod -aG wheel *username*. This will add the user to the wheel, which is fancy centos for privileged user. 

# ssh session
literally just type ssh *username@machine.name . Then enter your password. That's it, you're in.
Then you can do everything as if you were in the machine. 
# Some extra commands
 "sudo -i" --> Puts you into the root until you type "exit"
  | "sudo [command]" --> Executes the command through the root, then gives you normal permissions again
    | "pwd" --> Shows the present working directory
    | "cd [name" --> Navigates to the specified directory ("cd .." navigates to the parent directory of the directory you're currently on)
    | "ls" --> Lists the contents of the directory
    | "ls -l" --> Long lists of files and directories
    | "ls -la" --> Lists hidden files in the directory as well as other files.
    | "man [command]" --> Gives you the manual for the specific command
    | "cd ~" --> Shortcut for home directory
    | "mkdir [name]" --> Creates directory with specified name ("cd sys255/" is an example to enter directory)
    | "groups" --> Displays the groups your user has been assigned to
    | "history" --> Shows all previous commands used (for the first 10 commands used, use "history | head -n 10")
   | "vi /path/to/file/" --> Brings up the vi text editor to view files (type : and then q! then enter to leave without saving, remove the ! to save"
    | "cat [filename]" --> Prints the contents of a file
    | "cp [to be copied] [place where copy goes]" --> Copies a directory and adds it to another directory
    | "cat /directory/file | grep 'something'" --> Returns the text inside of the file that ONLY includes 'something'
    | "who" --> Tells you who is currently logged on to the system