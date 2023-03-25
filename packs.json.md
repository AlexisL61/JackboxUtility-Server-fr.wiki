# Description

The `packs.json` file is where all of your data for packs and tags are.

# Doc

| Variable | Type | Description |
|----------|-------------|---------|
| tags | Array\<[Tag](#tag)\> | Tags used by games |
| packs | Array\<[Pack](#pack)\> | Packs available |

## Tag

| Variable | Type | Description |
|----------|-------------|---------|
| id | String | Id of the tag (it should be unique) |
| name | String | Name of the tag |
| icon | String | FluentUI Icon's name (icons can be find in https://bdlukaa.github.io/fluent_ui/ in the icons part) |
| description | String | Description of the tag |

## Pack

| Variable | Type | Description |
|----------|-------------|---------|
| id | String | Id of the pack (it should be unique) |
| name | String | Name of the pack |
| description | String | Description of the pack |
| icon | String | Icon of the pack in the app (it should be a ico, png, jpg... file) |
| background | String | Background of the pack in the app (it should be a png, jpg... file) |
| patchs | Array\<[PackPatch](#packpatch)\> | Patchs available for this pack |
| executables | Object:{windows:String, mac: String, linux:String} | Executables name for this pack |
| games | Array\<[Game](#game)\> | Games available in this pack |

## Game

| Variable | Type | Description |
|----------|-------------|---------|
| id | String | Id of the game (it should be unique) |
| name | String | Name of the game |
| background | String | Background of the pack in the app (it should be a png, jpg... file) |
| path | String | Location of the game in the pack |
| patchs | Array\<[GamePatch](#gamepatch)\> | Patchs available for this game |
| game_info | [GameInfo](#gameinfo) | Informations about this game |

## GameInfo

| Variable | Type | Description |
|----------|-------------|---------|
| players | Object : {min:number, max:number} | Number of participants in this game |
| length | String | Length of the game |
| type | String : "VERSUS" \| "COOP" \| "TEAM" | Type of the game |
| translation | String : "ENGLISH" \| "NATIVELY_TRANSLATED" \| "COMMUNITY_TRANSLATED" | Translation of the game |
| tagline | String | Tagline of the game |
| small_description | String | Small description of the game |
| description | String | Description of the game |
| images | Array<String> | Images for this game |
| tags | Array<String> | A list of tags (id of the tags) |

