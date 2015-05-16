# Bottlenose Automatic Backups

Bottlenose will soon support automatic remote backups to a properly configured Linux server using rsync and btrfs.

## Setting up Backups

### Set up the Backup Server

* Get a server with enough disk space.
 * Backups with this system should be very efficient, but you still probably want
   twice as much disk space as your Bottlenose install w/ user data.
 * A VPS is fine, *if* it lets you install an OS with a non-standard filesystem.
* Install Ubuntu Server 14.04, selecting 'btrfs' as the file system.
 * One root partition is fine, creating a separate btrfs /home partition is fine too.
 * Remember to make a swap partition, since btrfs doesn't play nice with swap files.
* Install some software:
 * sudo apt-get install openssh-server snapper
* Create your new user.
 * Make their home directory a btrfs subvolume.
 * Create a snapper config named after the user for their home directory.
* Edit the /etc/snapper/configs/new_user and set / verify these settings:
 * ALLOW_USERS="your_user"
 * NUMBER_CLEANUP="no"
 * TIMELINE_CREATE="no"
 * TIMELINE_CLEANUP="yes"
* Create an ssh key for the application account on your Bottlenose server.
* Add that key to ~user/.ssh/authorized_keys on the backup server.

### Setup the Bottlenose server

* Log in to Bottlenose as a site admin.
* Click 'Settings'
* Set the backup login to be "your_user@your_backup_server".
* Double check that the cronjob to run the backup process is set up by running "crontab -l"
  on the Bottlenose server as the bottlenose user.

## Notes

Backing up multiple bottlenose instances to the same server is not supported. It would mostly work, but you'd risk snapshots occurring in the middle of the backup process. This could cause corruption of the database dumps, which would be bad. This could be fixed by setting up a seperate btrfs subvolume mount and snapper config for each Bottlenose instance, but that's not currently supported.