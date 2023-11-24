Configuration files are primarily used to adjust game settings such as such as XP/Gathering/Taming rates and player stats. The config files used by ARK SA are located in the `/ark-server/ShooterGame/Saved/Config/WindowsServer` directory inside the container. The primary file you will modify is `GameUserSettings.ini`.

How you go about modifying these config files depends on how you want to handle your containers storage

# Container Storage Options

Currently this project's container uses a single volume that will store all data that needs to persist. Specifically it has a volume assigned to the `/ark-server` directory inside the container.

Here are a few options for handling the volume.

## Using Bind Mounts

Bind mounts allow you to map a directory on your system to a directory inside the container. For Windows users think mapping a folder (`C:\Users\user\server_files\ark_sa`) that will hold the data inside the `/ark-server` directory inside the container. For Linux users think mapping a directory (`/home/user/ark-sa`) that will hold the data inside the `/ark-server` directory inside the container.

The primary advantage to this method is you can directly modify files using your systems normal OS and applications.

**I recommend this approach for those not experienced with Docker.**

Below is an example of using a bind mount with docker run. This is mapping the `C:\Users\johnny\ark-data` folder to the containers `/ark-server` directory:

```bash
$ docker run -d \
  ...
  -v /mnt/c/Users/johnny/ark-data:/ark-server \
  ...
```

In docker compose it would look like:
```yaml
---
version: '3'
services:
  ark-sa:
    container_name: ark
    image: johnnyknighten/ark-sa-server:latest
    ...
    volumes:
      - '/mnt/c/Users/johnny/ark-data:/ark-server'
    ...
```
## Using Docker Volumes

Docker volumes are storage units that are managed by Docker itself. Volumes are given an unique name and persist between restarts of a container. Although the data inside volumes are still stored in your host's file system, you do not directly modify the files like you would in a bind mount.

When using Docker Volumes you have a few options to modify the data they contain:
* Docker Desktop Options
  * You can use the Docker Desktop UI to manage the volume
    * Use the Volumes menu to find your container's volume then modify the files
    * Use the Container menu top find your container then go to the files section and modify the files 
* Bash/Powershell Options
  * Use [`docker cp`](https://docs.docker.com/engine/reference/commandline/cp/) to move files to and from your host and then to the container
  * Create an interactive shell then install a text editor inside the container, modify the files from inside, and then restart the container

### Example of Using `docker cp` To Edit Configs

This is written in terms of using bash. Your game server container needs to be running to perform this; `docker cp` cannot attach directly to a volume but rather a container with the volume mounted.

```bash
# Find your container's id or name
$ docker ps -q --filter "ancestor=ark-sa-server"

# Copy the file out of the container to your current directory
$ docker cp <container_name/id>:/ark-server/server/ShooterGame/Saved/Config/WindowsServer/GameUserSettings.ini .

# Modify the config and then copy it back into the container 
$ docker cp GameUserSettings.ini <container_name/id>:/ark-server/server/ShooterGame/Saved/Config/WindowsServer/GameUserSettings.ini

# Now restart the container
$ docker restart $(docker ps -q --filter "ancestor=ark-sa-server")
```

### Example of Editing Configs With Interactive Shell

```bash
# Opens a bash shell in the container (below assumes a single docker container for ARK SA is running) otherwise use `docker ps` to get the container id
$ docker exec -it $(docker ps -q --filter "ancestor=ark-sa-server") bash

# Now your inside the container
root@CONTAINER_ID:/ark-server$ apt-get update && apt-get install nano
root@CONTAINER_ID:/ark-server$ nano ./server/ShooterGame/Saved/Config/WindowsServer/GameUserSettings.ini
root@CONTAINER_ID:/ark-server$ exit

# Now restart the container
$ docker restart $(docker ps -q --filter "ancestor=ark-sa-server")
```

## Finding Config Settings You Want To Change

An easy way to find what config files you want to modify/set is to start a single player ARK SA game and configure it as you would want your dedicated server to be setup. Then go to `PATH_TO_STEAM\Steam\steamapps\common\ARK Survival Ascended\ShooterGame\Saved\Config\Windows` and take a look through the .ini files in that directory. The main file of interest will be `GameUserSettings.ini`. You can also look at the other .ini files to see what other settings that are available to you. Then either copy entire ini files into your server config folder or just copy the specific settings you want to change.

Note - Some of the environment variable settings will also be copied into the config files, such as the server name and passwords. If you manually change these fields in the config file, make sure to also update the environment variables to match otherwise you may experience issues.

# New GameUserSettings.ini Template Process (11/19/2023)

As of 11/19/2023 the way `GameUserSettings.ini` is generated in this container has changed. Somewhere around server version 26.38 of the dedicated server, a number of server launch command args stopped working. To work around this, the only option was to ensure those cmd args appeared in `GameUserSettings.ini`. A long term goal of this project is to make `GameUserSettings.ini` 100% configurable via Environment Variables, but since this issue impacted the current use of the image, a quick fix was needed. The  fix is in the form of a simple `GameUserSettings.ini` template script that injects the cmd args environment variables into a `GameUserSettings.ini` template. See [bin/ark-sa/configs](bin/ark-sa/configs) for more implementation details. 

The only environment variables impacted by this change are: `ARK_SERVER_NAME`, `ARK_ENABLE_RCON`, `ARK_RCON_PORT`, `ARK_MAX_PLAYERS`, `ARK_SERVER_PASSWORD`, `ARK_SERVER_ADMIN_PASSWORD`, and `ARK_ENABLE_PVE`.

If you make any changes to the above environment variables, you will need to restart the container with `ARK_REBUILD_CONFIG=True` to force the template script to run again. This will overwrite your GameUserSettings.ini and make a new one with the values in [`GameUserSettings.template.ini`](ark-sa/config-templating/GameUserSettings.template.ini) and inject it with your new environment variable values. Make a copy of your existing config if needed and update the newly generated `GameUserSettings.ini` with your old values. Another alternative is to manually update the `GameUserSettings.ini` file to match your new environment variable values and then restart the container.

Remember to set `ARK_REBUILD_CONFIG=False` (its default value) unless you want `GameUserSettings.ini` to be rewritten with the template every container launch (not recommended). This will make `GameUserSettings.ini` always match the values in [`GameUserSettings.template.ini`](ark-sa/config-templating/GameUserSettings.template.ini).

## New Users

For new users of this image, there is nothing you need to do. The new template script will execute in your first launch of your server. 

## Existing users

Make a copy of your existing `GameUserSettings.ini` then set `ARK_REBUILD_CONFIG=True` and restart your container. This will overwrite your current `GameUserSettings.ini` with the values in [`GameUserSettings.template.ini`](ark-sa/config-templating/GameUserSettings.template.ini). Then copy any of your old settings into the new `GameUserSettings.ini` and restart the container with `ARK_REBUILD_CONFIG=False`.