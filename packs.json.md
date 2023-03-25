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
| loader | [Loader](#loader)| Loader for this pack |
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
| loader | [Loader](#loader)| Loader for this game |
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

## GamePatch

| Variable | Type | Description |
|----------|-------------|---------|
| id | String | Id of the patch (it should be unique) |
| name | String | Name of the patch |
| small_description | String | Small description for this game |
| description | String | Description for the game |
| authors | String | Authors of this patch |
| version | String | Version number for this patch |
| patch_path | String | Path of the patch on the server (in zip format) |
| patch_type | Object : {game_text:boolean, game_assets:boolean, game_subtitles:boolean, website:boolean, audios:boolean} | Patch's type |

## Loader

The loader is a zip containing files for the FastLauncher feature on the app

| Variable | Type | Description |
|----------|-------------|---------|
| path | String | Path of the zip on the server |
| version | String | Version of the zip on the server |