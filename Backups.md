# Bottlenose Automatic Backups

Bottlenose will soon support automatic remote backups to a properly configured Linux server using rsync and btrfs.

## Setting up Backups

* Set up or get root access to a Linux server, preferably off site, with /home on a btrfs filesystem.
* Create an ssh key for the application account on your Bottlenose server.
* Add that key to authorized_keys on the backup server.

TODO: Finish backup support and instructions.