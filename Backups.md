# Automated Backups

This container image has a few options for automatically backing up your server data:
* Backup On Container Stop
  * Set `ARK_BACKUP_ON_STOP=True`
* Backup When Scheduled Restarts Happen
* Backup On A Schedule

The backups that are created tar and gzipped by default, but can be zipped if you set `ARK_ZIP_BACKUPS=True`.

# Manual Backup

## Using Supervisorctl On A Running Container

## Using a Helper Container

## Using a Bind Mount

# Resorting Backups