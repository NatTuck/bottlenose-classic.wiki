# Bottlenose Automatic Backups

Bottlenose will soon support automatic remote backups to a properly configured Linux server using rsync and btrfs.

## Setting up Backups

### Set up the Backup Server

* Install Ubuntu Server 14.04, selecting 'btrfs' as the file system.
** One root partition is fine, Ubuntu will create a @home subvolume for /home
** Creating a separate btrfs /home partition is fine too.
** Remember to make a swap partition, since btrfs doesn't play nice with swap files.

      root# apt-get install openssh-server snapper
      root# snapper create-config /home
      root# chmod a+rx /home/.snapshots

* Edit the /etc/snapper/configs/root

    // Edit these
    ALLOW_USERS="your_user"
    NUMBER_CLEANUP="no"
    TIMELINE_CREATE="no"

    // Verify these
    TIMELINE_CLEANUP="yes"

    // Make sure the other TIMELINE_* options are reasonable.

* Create an ssh key for the application account on your Bottlenose server.
* Add that key to ~user/.ssh/authorized_keys on the backup server.

# Setup the Bottlenose server

* Log in to Bottlenose as a site admin.
* Click 'Settings'
* Set the backup login to be "your_user@your_backup_server".
* Double check that the cronjob to run the backup process is set up by running "crontab -l"
  on the Bottlenose server as the bottlenose user.