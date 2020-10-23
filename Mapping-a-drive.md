1. Open group policy management. 
2. Add the gpo to the group, computer or OU or whatever you want to add the drive to. 
3. Edit GPO. Go to User Configuration > Preferences > Windows Settings > Drive Maps
4. Select the location of the drive. This is what will become your mapped drive. So it can be a folder. 
5. Select the rest of the details.
6. Apply and OK
7. gpupdate
It should be visible. 