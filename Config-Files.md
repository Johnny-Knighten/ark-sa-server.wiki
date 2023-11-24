Configuration files are primarily used to adjust settings such as such as XP/Gathering/Taming rates and player stats. The config files are located in the `/ark-server/ShooterGame/Saved/Config/WindowsServer` directory inside the container and the primary file you will modify is `GameUserSettings.ini`.

# Using Bind Mounts

If you use a bind mount to attach to /ark-server, you can modify the config files directly on the host.

**I recommend this approach for those not experienced with Docker. It will allow you to modify files directly with applications such as notepad.**

Bind mounts are when you mount a directory from your host and map it to a directory inside of the container. From a Windows perspective, this is like picking a folder on your computer to store you server data and mapping that folder into the container.

Below is an example of using a bind mount with docker run. This is mapping the `C:\Users\johnny\ark-data ` folder to the containers /ark-server directory:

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

When using Docker Volumes you have a few options:
* If using Docker Desktop
  * You can use the Docker Desktop UI to manage the volume
    * Find the container then go to the files section and modify files from there (right click Edit File)
* If using Bash/Powershell
  * You will need to copy the config files out of the volume, make your changes, and then copy them back in (will not show an example of this)
  * Another alternative for docker volume usage is to open a bash shell in the container while it is running, install a text editor (current builds don't have them preinstalled), modify the files from there, and then restart the container.

Here is an example of installing nano in the container and modifying the config file as it runs:

```bash
# Open a bash shell in the container (below assumes a single docker container for ARK SA is running) otherwise use `docker ps` to get the container id
$ docker exec -it $(docker ps -q --filter "ancestor=ark-sa-server") bash

# Now your inside the container
root@CONTAINER_ID:/ark-server$ apt-get update && apt-get install nano
root@CONTAINER_ID:/ark-server$ nano ./server/ShooterGame/Saved/Config/WindowsServer/GameUserSettings.ini
root@CONTAINER_ID:/ark-server$ exit

# Now restart the container
$ docker restart $(docker ps -q --filter "ancestor=ark-sa-server")
```

## Finding Config Settings You Want To Change

An easy way to find what config files you want to modify/set is to start a single player ARK SA game and configure it as you would want your dedicated server to be setup. Then go to `PATH_TO_STEAM\Steam\steamapps\common\ARK Survival Ascended\ShooterGame\Saved\Config\Windows` and take a look through the .ini files in that directory. The main file of interest will be `GameUserSettings.ini`. You can also look at the other .ini files to see what other settings are available to you. Then either copy entire ini files into your server config folder or just copy the specific settings you want to change.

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