# Description

The `info.json` file is the main json file for your server. It defines the endpoints used by the app and the name, image and description of your server.

# Doc 

| Variable | Type | Description| Example |
|----------|-------------|---------|---------|
| id | String | ID of your server | "jackbox_patch_server" |
| name | String | Name of your server | "Jackbox Patch Server" |
| description | String | Small description of your server | "The server for sharing my own patchs !" |
| image | String | Image for your server in the app | "new_images/logo.png" |
| url | Object | URLs used by the app to retrieve data (packs and assets) | <pre>{<br>"api":"https://games.jbfr.fr/api/v2",<br>"assets":"https://games.jbfr.fr/assets"<br>}</pre> |

# Example 

<https://github.com/AlexisL61/JackboxUtility-Server-fr/blob/main/info.json>