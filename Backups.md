# Automated Backups

This container image has a few options for automatically backing up your server data:
* On Container Stop
  * Set `ARK_BACKUP_ON_STOP=True`
* When Scheduled Restarts Occurs
  * Set `ARK_BACKUP_ON_SCHEDULED_RESTART=True`
* Before A Scheduled Update
  * Set `ARK_BACKUP_BEFORE_UPDATE=True`
* On A Schedule
  * Set `ARK_SCHEDULED_BACKUP=True`
  * Set the CRON Using `ARK_BACKUP_CRON=0 6 * * *`

The backups are compressed to `tar.gz` files by default, but `zip` can be used if you set `ARK_ZIP_BACKUPS=True`.

## Backup On Container Stop - Docker Timeout Considerations

By default once a docker image is stopped/killed it has 10 seconds before all remaining running process are force killed. The `ARK_BACKUP_ON_STOP` backup setting is designed in such a way that the backup process will always be one of the last processes running. As your server files grow so will the duration it takes to backup(and tar.gz/zip) your files. Because of this, there is a non-trivial chance that your backup process may get stopped in the middle of performing a backup. To combat this, you will need to adjust the timeout settings of your `docker run/stop/compose` command.

In general all of the internal process management settings allow a max wait time of 600 seconds. I suggest using 600 as your timeout in the upcoming examples.

### Docker Run/Stop

If you execute a `docker run` command not detached (without the `-d` param) you will need to use the `--stop-timeout` parameter.

```bash
$ docker run --stop-time 600 ... OTHER SETTINGS HERE ...johnnyknighten/ark-sa-server:latest
```

When you hit CTRL+C the timeout will be 600 seconds until the final process is killed, ensuring enough time for your backup to complete.

See the [`stop-timeout`](https://docs.docker.com/engine/reference/commandline/run/#stop-timeout) documentation section of the official `docker run` docs for more info.

If you execute a `docker run` command detached (with the `-d` param) you will need to use the `docker stop` command with the `-t` parameter.

```bash
$ docker run -d --name ark ... OTHER SETTINGS HERE ...johnnyknighten/ark-sa-server:latest
$ docker stop -t 600 ark
```

### Docker Compose

If you execute a `docker compose up` command not detached (without the `-d` param) you will need to use the `-t` parameter.

```bash
$ docker compose up -t 600
```

When you hit CTRL+C the timeout will be 600 seconds until the final process is killed, ensuring enough time for your backup to complete.

If you execute a `docker compose up` command detached (with the `-d` param) you will need to use the `docker compose down` command with the `-t` parameter.

```bash
$ docker compose up -d
$ docker compose down -t 600
```

# Manual Backup and Extraction To Your System

## Using `Supervisorctl` and `docker cp` 

This assumes that the ARK SA server container is still running or stopped, you will need to be able to get your container's ID.

Start by finding your container's ID, then open an interactive bash shell inside the container. Execute the required `supervisorctl` commands to stop the server, then launch the back up process that will also restart the server.

```bash
$ docker ps

$ docker exec -it CONTAINER_ID bash

$ supervisorctl stop ark-sa-server
$ supervisorctl start ark-sa-backup-and-restart
```
**The above steps can be skipped if you already have a backup in the `/ark-server/backups` directory that you want.**

Then you will use docker cp to copy the backups to your current working directory.

```bash
$ docker cp CONTAINER_ID:/ark-server/backups $(pwd)
```
If you only want to extract a single specific backup:

```bash
$ docker cp CONTAINER_ID:/ark-server/backups/ark-sa-server-DATETIME.tar.gz $(pwd)
```

## Using a Bind Mount

If you are using bind mounts you have a lot of flexibility since you have all the tools of your host system at your disposal.

To make your own backup, simply copy the files `/ark-server/server/ShooterGame/Saved` (where ever you bind mounted `/ark-server/server`) and place them where you want them. Then its up to you if you want to compress them.

For extracting the backups stored in `/ark-server/backups`, just copy them right out of your bind mount.

# Restoring Backups

## Using Supervisorctl On A Running Container

Start by finding your container's ID, then open an interactive bash shell inside the container. Then you will: stop the server, delete current files in `/ark-server/server/ShooterGame/Saved`, extract the backup to `/ark-server/server/ShooterGame/Saved`, and finally restart the server.

```bash
$ docker ps

$ docker exec -it CONTAINER_ID bash

$ supervisorctl stop ark-sa-server

$ rm -rf "${ARK_SERVER_DIR}/ShooterGame/Saved"/*

# For tar.gz
$ tar -xzf "${ARK_BACKUPS_DIR}/ark-sa-server-DATETIME.tar.gz" -C "${ARK_SERVER_DIR}/ShooterGame/Saved"

# For zip
$ unzip "${ARK_BACKUPS_DIR}/ark-sa-server-DATETIME.zip" -d "${ARK_SERVER_DIR}/ShooterGame/Saved"

$ supervisorctl start ark-sa-server
```

## Using Bind Mounts

Restoring files using bind mounts is the easiest method of restoring from one of your backups.

1. Stop the ARK SA container
    * `docker stop CONTAINERID`
2. Find the backup you want to restore
    * Should being in the directory you bind mounted to `/ark-server/backups`
3. Extract the backup
    * Unzip or Un tar.gz depending on your config
4. Delete all files/folders contain inside `/ark-server/server/ShooterGame/Saved`
    * Again this will be inside the directory you bind mounted to `/ark-server/server`
5. Copy the files you extracted in step 3 to `/ark-server/server/ShooterGame/Saved`
    * The backups container all folders in the path, you specifically want to copy the data from the backup `Saved` folder into your bind mounted `Saved` folder
6. Restart your container