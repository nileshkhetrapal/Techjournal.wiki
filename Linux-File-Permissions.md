https://www.thegeekdiary.com/linux-file-directory-permissions-cheat-sheet/
https://www.pluralsight.com/blog/it-ops/linux-file-permissions
To add a group-
groupadd <name of group>

To give or take file permissions-
chmod u/g/o + r/w/x filename/directory
has to be done by sudo

to add users to a group
usermod -aG <group> <name>

To add a group to a folder
chgrp <group name> <folder name>