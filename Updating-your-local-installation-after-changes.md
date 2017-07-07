After updating your local repository you can easily update you local installation.

Assuming you local installation is *not* running you can run

```
make clean setup compile install
```
In your friendup main folder.

If your instance is running and you only want to update modules or workspace files you can run

```
make updatefiles
```
To just update those files. *Note!* we recommend to have an open session in a browser before running this command as you need to run the Clean cache command from the Workspace menu to force FriendCore to read the new files.