# About

Configuration files are primarily used to adjust game settings such as such as XP/Gathering/Taming rates and player stats. The config files used by ARK SA are located in the `/ark-server/server/ShooterGame/Saved/Config/WindowsServer` directory inside the container. The primary file you will modify is `GameUserSettings.ini`.

This container offers two primary ways to mange your configurations files.

* Managing The Config Files Yourself
* Via Environment Variables

**Note - Environment variables are the first class citizen in terms of configuration. Configuration defined with environment variables will always overwrite any config file you manually supply to the container.**

## IMPORTANT - Special Configuration Environment Variables

There are a set of environment variables that will always be used to update `GameUserSettings.ini`. These variables are essential for the server to behave as expected. If you supply a `GameUserSettings.ini` with values different than those specified in your environment variables they will be overwritten by the values of your environment variable. Always adjust these variables by changing the environment variables, it is not good enough to manually change them in the `GameUserSettings.ini` as they will always be overwritten.

These special variables are:
* `SERVER_NAME`
* `SERVER_PASSWORD`
* `ADMIN_PASSWORD`
* `MAX_PLAYERS`
* `ENABLE_PVE`
* `ENABLE_RCON`
* `RCON_PORT`

### **Do Not Use Equivalent `CONFIG_` Variables To Control The Special Environment Variables**

All of the variables listed about technically could be set using their matching `CONFIG_` based variable, **BUT DO NOT DO THIS**. The container converts the above variables into their respective `CONFIG_` during the container bootstrap. If you supply the the associated `CONFIG_` variable it will always be overwritten.


Here is the required environment variables and their corresponding 
* `SERVER_NAME`
  * `CONFIG_GameUserSettings_SessionSettings_SessionName=`
* `SERVER_PASSWORD`
  * `CONFIG_GameUserSettings_ServerSettings_ServerPassword=`
* `ADMIN_PASSWORD`
  * `CONFIG_GameUserSettings_ServerSettings_ServerAdminPassword=`
* `MAX_PLAYERS`
  * `CONFIG_GameUserSettings_SLASH_Script_SLASH_Engine_DOT_GameSession_MaxPlayers=`
* `ENABLE_PVE`
  * `CONFIG_GameUserSettings_ServerSettings_ServerPVE=`
* `ENABLE_RCON`
  * `CONFIG_GameUserSettings_ServerSettings_RCONEnabled=`
* `RCON_PORT`
  * `CONFIG_GameUserSettings_ServerSettings_RCONPort=`


# Managing The Config Files Directly

When going this route you are responsible for creating/updating all config files yourself.

How you go about modifying these config files depends on how you want to handle your containers storage(aka volumes and mounts).

## Container Storage Options

This container uses three different volumes, but the one where the config files are stored is the the `/ark-server/server` volume. All config files are stored in `/ark-server/server/ShooterGame/Saved/Config/WindowsServer`.

Here are a few options for handling the volume.

### Using Bind Mounts

Bind mounts allow you to map a directory on your system to a directory inside the container. For Windows users think mapping a folder (`C:\Users\user\server_files\ark_sa\server`) that will hold the data inside the `/ark-server/server` directory inside the container. For Linux users think mapping a directory (`/home/user/ark-sa/server`) that will hold the data inside the `/ark-server/server` directory inside the container.

The primary advantage to this method is you can directly modify files using your systems normal OS and applications.

**I recommend this approach for those not experienced with Docker.**

Below is an example of using a bind mount with docker run. This is mapping the `C:\Users\johnny\ark-data` folder to the containers `/ark-server` directory:

```bash
$ docker run -d \
  ...
  -v /mnt/c/Users/johnny/ark-data/server:/ark-server/server \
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
      - '/mnt/c/Users/johnny/ark-data/server:/ark-server/server'
    ...
```
### Using Docker Volumes

Docker volumes are storage units that are managed by Docker itself. Volumes are given an unique name and persist between restarts of a container. Although the data inside volumes are still stored in your host's file system, you do not directly modify the files like you would in a bind mount.

When using Docker Volumes you have a few options to modify the data they contain:
* Docker Desktop Options
  * You can use the Docker Desktop UI to manage the volume
    * Use the Volumes menu to find your container's volume then modify the files
    * Use the Container menu top find your container then go to the files section and modify the files 
* Bash/Powershell Options
  * Use [`docker cp`](https://docs.docker.com/engine/reference/commandline/cp/) to move files to and from your host and then to the container
  * Create an interactive shell then install a text editor inside the container, modify the files from inside, and then restart the container

#### Example of Using `docker cp` To Edit Configs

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

#### Example of Editing Configs With Interactive Shell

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

### Finding Config Settings You Want To Change

An easy way to find what config files you want to modify/set is to start a single player ARK SA game and configure it as you would want your dedicated server to be setup. Then go to `PATH_TO_STEAM\Steam\steamapps\common\ARK Survival Ascended\ShooterGame\Saved\Config\Windows` and take a look through the .ini files in that directory. The main file of interest will be `GameUserSettings.ini`. You can also look at the other .ini files to see what other settings that are available to you. Then either copy entire ini files into your server config folder or just copy the specific settings you want to change.

Note - Some of the environment variable settings will also be copied into the config files, such as the server name and passwords. If you manually change these fields in the config file, make sure to also update the environment variables to match otherwise you may experience issues.

# Managing Config Files Via Environment Variables

You can manage your server's config files via environment variables. In the current implementation, any environment variable prefixed with `CONFIG_` will be used for config file generation. The data after the prefix will be used to specify the config file, the section, the variable, and then its value. You do not have to be exhaustive and define an environment variable for every single variable in the config file (unless you really do not use a single default value), the ARK SA dedicated server uses defaults for missing variables and will inject some of them directly into the `GameUserSettings.ini` file.

The general environment variable template looks like this: `CONFIG_<config_file>_<section>_<variable>=<value>`. In `<config_file>` you do not need to specify the extension, all config files generated will be `.ini` files. The `<section>` part of the variable is the most complicated to setup, because sometimes sections will contains special characters like slashes and dots. In these cases you will need to replace the special characters (right now only `/` and `.` are supported) with special tokens. Specifically, `/` should be replaced with `_SLASH_` and `.` should be replaced with `_DOT_`. For example, if you wanted to set a variable in the `[/Script/Engine.GameUserSettings]` section, use this in the section section of the environment variable name: `_SLASH_Script_SLASH_Engine_DOT_GameUserSettings_`. Finally, the `<variable>` part of the variable is the name of the variable in the config file and the `<value>`  is the value you want to set the variable to.

## Things To Know/Do

* Use exact spelling and exact capitalization for the config file, section, variable name, and value.
* Changing the value of an `CONFIG_` will update the its target ConfigFile
* If you change the Config File, Section, or Variable Name the original config entry will not be delete, but a new entry will be added
  * Will require manual clean up of the uneedded old variables similar to the next bullet point
* If you set a config via an `CONFIG_`, removing the `CONFIG_` doesn't delete it from the config file (at time of writing)
  * If you remove the `CONFIG_` the old value will still be present in the config
  * You need to do one of the following:
    * Edit the config file manually and delete it, then on next server boot it will be update to the server default
    * Keep the `CONFIG_` but set its value to the default value

## Examples

### Example 1
This example is for configuring the GameUserSettings.ini file. 
```ini
# GameUserSettings.ini
...
[/Script/Engine.GameSession]
MaxPlayers=70
...
```

The following environment variables would be used:

```bash
CONFIG_GameUserSettings_SLASH_Script_SLASH_Engine_DOT_GameSession_MaxPlayers=70
```

### Example 2

```bash
CONFIG_Test_Test_Section_Var=Value
```

Creates

```ini
#Test.ini
[Test_Section]
Var = Value
```

### Example 3

```bash
CONFIG_Test_Test_DOT_Section_Var=Test
```

Creates
  
```ini
#Test.ini
[Test.Section]
Var = Test
```

## Non Exhaustive List Of Config Vars
```bash
CONFIG_GameUserSettings_ServerSettings_DifficultyOffset=0.20
CONFIG_GameUserSettings_ServerSettings_PlayerDamageMultiplier=1.0
CONFIG_GameUserSettings_ServerSettings_StructureResistanceMultiplier=1.0
CONFIG_GameUserSettings_ServerSettings_XPMultiplier=1.0
CONFIG_GameUserSettings_ServerSettings_TamingSpeedMultiplier=1.0
CONFIG_GameUserSettings_ServerSettings_HarvestAmountMultiplier=1.0
CONFIG_GameUserSettings_ServerSettings_PlayerCharacterWaterDrainMultiplier=1.0
CONFIG_GameUserSettings_ServerSettings_PlayerCharacterFoodDrainMultiplier=1.0
CONFIG_GameUserSettings_ServerSettings_DinoCharacterFoodDrainMultiplier=1.0
CONFIG_GameUserSettings_ServerSettings_PlayerCharacterStaminaDrainMultiplier=1.0
CONFIG_GameUserSettings_ServerSettings_DinoCharacterStaminaDrainMultiplier=1.0
CONFIG_GameUserSettings_ServerSettings_PlayerCharacterHealthRecoveryMultiplier=1.0
CONFIG_GameUserSettings_ServerSettings_DinoCharacterHealthRecoveryMultiplier=1.0
CONFIG_GameUserSettings_ServerSettings_HarvestHealthMultiplier=1.0
CONFIG_GameUserSettings_ServerSettings_StartTimeOverride=False
CONFIG_GameUserSettings_ServerSettings_StartTimeHour=10.0
CONFIG_GameUserSettings_ServerSettings_ListenServerTetherDistanceMultiplier=1.0
CONFIG_GameUserSettings_ServerSettings_RaidDinoCharacterFoodDrainMultiplier=1.0
CONFIG_GameUserSettings_ServerSettings_StructurePreventResourceRadiusMultiplier=1.0
CONFIG_GameUserSettings_ServerSettings_PvEDinoDecayPeriodMultiplier=1.0
CONFIG_GameUserSettings_ServerSettings_AllowRaidDinoFeeding=False
CONFIG_GameUserSettings_ServerSettings_PerPlatformMaxStructuresMultiplier=1
CONFIG_GameUserSettings_ServerSettings_GlobalVoiceChat=False
CONFIG_GameUserSettings_ServerSettings_ProximityChat=False
CONFIG_GameUserSettings_ServerSettings_NoTributeDownloads=False
CONFIG_GameUserSettings_ServerSettings_AllowThirdPersonPlayer=True
CONFIG_GameUserSettings_ServerSettings_AlwaysNotifyPlayerLeft=False
CONFIG_GameUserSettings_ServerSettings_DontAlwaysNotifyPlayerJoined=False
CONFIG_GameUserSettings_ServerSettings_ServerHardcore=False
CONFIG_GameUserSettings_ServerSettings_ServerPVE=True
CONFIG_GameUserSettings_ServerSettings_ServerCrosshair=True
CONFIG_GameUserSettings_ServerSettings_ServerForceNoHUD=False
CONFIG_GameUserSettings_ServerSettings_ShowMapPlayerLocation=True
CONFIG_GameUserSettings_ServerSettings_EnablePvPGamma=True
CONFIG_GameUserSettings_ServerSettings_DisableStructureDecayPvE=False
CONFIG_GameUserSettings_ServerSettings_AllowFlyerCarryPvE=False
CONFIG_GameUserSettings_ServerSettings_OnlyAllowSpecifiedEngrams=False
CONFIG_GameUserSettings_ServerSettings_AllowHideDamageSourceFromLogs=True
CONFIG_GameUserSettings_ServerSettings_RandomSupplyCratePoints=False
CONFIG_GameUserSettings_ServerSettings_DisableWeatherFog=False
CONFIG_GameUserSettings_ServerSettings_PreventDownloadSurvivors=False
CONFIG_GameUserSettings_ServerSettings_PreventDownloadItems=False
CONFIG_GameUserSettings_ServerSettings_PreventDownloadDinos=False
CONFIG_GameUserSettings_ServerSettings_DisablePvEGamma=False
CONFIG_GameUserSettings_ServerSettings_DisableDinoDecayPvE=False
CONFIG_GameUserSettings_ServerSettings_AdminLogging=False
CONFIG_GameUserSettings_ServerSettings_AllowCaveBuildingPvE=False
CONFIG_GameUserSettings_ServerSettings_ForceAllowCaveFlyers=False
CONFIG_GameUserSettings_ServerSettings_PreventOfflinePvP=False
CONFIG_GameUserSettings_ServerSettings_PvPDinoDecay=False
CONFIG_GameUserSettings_ServerSettings_OverrideStructurePlatformPrevention=False
CONFIG_GameUserSettings_ServerSettings_AllowAnyoneBabyImprintCuddle=False
CONFIG_GameUserSettings_ServerSettings_DisableImprintDinoBuff=False
CONFIG_GameUserSettings_ServerSettings_ShowFloatingDamageText=False
CONFIG_GameUserSettings_ServerSettings_PreventDiseases=False
CONFIG_GameUserSettings_ServerSettings_NonPermanentDiseases=False
CONFIG_GameUserSettings_ServerSettings_EnableExtraStructurePreventionVolumes=False
CONFIG_GameUserSettings_ServerSettings_PreventTribeAlliances=False
CONFIG_GameUserSettings_ServerSettings_bAllowSpeedLeveling=False
CONFIG_GameUserSettings_ServerSettings_bAllowFlyerSpeedLeveling=False
CONFIG_GameUserSettings_ServerSettings_PreventOfflinePvPInterval=-0
CONFIG_GameUserSettings_ServerSettings_CraftingSkillBonusMultiplier=1
CONFIG_GameUserSettings_ServerSettings_SupplyCrateLootQualityMultiplier=1
CONFIG_GameUserSettings_ServerSettings_ActiveEvent=
CONFIG_GameUserSettings_ServerSettings_OverrideStartTime=False
CONFIG_GameUserSettings_ServerSettings_ActiveMapMod=0
CONFIG_GameUserSettings_ServerSettings_RCONEnabled=True
CONFIG_GameUserSettings_ServerSettings_RCONPort=27020
CONFIG_GameUserSettings_ServerSettings_TheMaxStructuresInRange=10500
CONFIG_GameUserSettings_ServerSettings_OxygenSwimSpeedStatMultiplier=1
CONFIG_GameUserSettings_ServerSettings_TribeNameChangeCooldown=15
CONFIG_GameUserSettings_ServerSettings_PlatformSaddleBuildAreaBoundsMultiplier=1
CONFIG_GameUserSettings_ServerSettings_AlwaysAllowStructurePickup=True
CONFIG_GameUserSettings_ServerSettings_StructurePickupTimeAfterPlacement=30
CONFIG_GameUserSettings_ServerSettings_StructurePickupHoldDuration=0.5
CONFIG_GameUserSettings_ServerSettings_KickIdlePlayersPeriod=3600
CONFIG_GameUserSettings_ServerSettings_AutoSavePeriodMinutes=15
CONFIG_GameUserSettings_ServerSettings_MaxTamedDinos=5000
CONFIG_GameUserSettings_ServerSettings_ItemStackSizeMultiplier=1
CONFIG_GameUserSettings_ServerSettings_RCONServerGameLogBuffer=600
CONFIG_GameUserSettings_ServerSettings_ImplantSuicideCD=28800
CONFIG_GameUserSettings_ServerSettings_AllowHitMarkers=True
CONFIG_GameUserSettings_ServerSettings_ServerPassword=test123
CONFIG_GameUserSettings_ServerSettings_ServerAdminPassword=test1234
CONFIG_GameUserSettings_ServerSettings_DayCycleSpeedScale=1.0
CONFIG_GameUserSettings_ServerSettings_DayTimeSpeedScale=1.0
CONFIG_GameUserSettings_ServerSettings_NightTimeSpeedScale=1.0
CONFIG_GameUserSettings_ServerSettings_DinoDamageMultiplier=1.0
CONFIG_GameUserSettings_ServerSettings_StructureDamageMultiplier=1.0
CONFIG_GameUserSettings_ServerSettings_PlayerResistanceMultiplier=1.0
CONFIG_GameUserSettings_ServerSettings_DinoResistanceMultiplier=1.0
CONFIG_GameUserSettings_ServerSettings_PvEStructureDecayPeriodMultiplier=1.0

CONFIG_GameUserSettings_SessionSettings_SessionName=Test123

CONFIG_GameUserSettings_SLASH_Script_SLASH_Engine_DOT_GameSession_MaxPlayers=40
```

## Implementation Notes/Limitations

* Right now only `/` and `.` are supported as special characters in the section name. If you need to use other special characters, it will require modifications to the script.
* We do not supply any default values and do not use any form of templating. This gives the tool tons of flexibility, but we are depending on the ARK SA server to fill in the gaps. This needs to be monitored and if the ARK SA server changes, we may need to change the script and how ti operates. 
* We only support making `ini` files in `/ark-server/server/ShooterGame/Saved/Config/WindowsServer`. If you need to support other files types or directories, we would need to overhaul all variables and the script.
