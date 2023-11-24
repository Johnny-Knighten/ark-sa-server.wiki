# New GameUserSettings.ini Template Process (11/19/2023)

As of 11/19/2023 the way `GameUserSettings.ini` is generated in this container has changed. Somewhere around server version 26.38 of the dedicated server, a number of server launch command args stopped working. To work around this, the only option was to ensure those cmd args appeared in `GameUserSettings.ini`. A long term goal of this project is to make `GameUserSettings.ini` 100% configurable via Environment Variables, but since this issue impacted the current use of the image, a quick fix was needed. The  fix is in the form of a simple `GameUserSettings.ini` template script that injects the cmd args environment variables into a `GameUserSettings.ini` template. See [bin/ark-sa/configs](bin/ark-sa/configs) for more implementation details. 

The only environment variables impacted by this change are: `ARK_SERVER_NAME`, `ARK_ENABLE_RCON`, `ARK_RCON_PORT`, `ARK_MAX_PLAYERS`, `ARK_SERVER_PASSWORD`, `ARK_SERVER_ADMIN_PASSWORD`, and `ARK_ENABLE_PVE`.

If you make any changes to the above environment variables, you will need to restart the container with `ARK_REBUILD_CONFIG=True` to force the template script to run again. This will overwrite your GameUserSettings.ini and make a new one with the values in [`GameUserSettings.template.ini`](ark-sa/config-templating/GameUserSettings.template.ini) and inject it with your new environment variable values. Make a copy of your existing config if needed and update the newly generated `GameUserSettings.ini` with your old values. Another alternative is to manually update the `GameUserSettings.ini` file to match your new environment variable values and then restart the container.

Remember to set `ARK_REBUILD_CONFIG=False` (its default value) unless you want `GameUserSettings.ini` to be rewritten with the template every container launch (not recommended). This will make `GameUserSettings.ini` always match the values in [`GameUserSettings.template.ini`](ark-sa/config-templating/GameUserSettings.template.ini).

## New Users

For new users of this image, there is nothing you need to do. The new template script will execute in your first launch of your server. 

## Existing users

Make a copy of your existing `GameUserSettings.ini` then set `ARK_REBUILD_CONFIG=True` and restart your container. This will overwrite your current `GameUserSettings.ini` with the values in [`GameUserSettings.template.ini`](ark-sa/config-templating/GameUserSettings.template.ini). Then copy any of your old settings into the new `GameUserSettings.ini` and restart the container with `ARK_REBUILD_CONFIG=False`.