## General
* Setup the server as specified here till you reach step 6: https://github.com/Grasscutters/Grasscutter/wiki/Running#starting-the-server
* Download https://github.com/Hartie95/CustomGCResources/archive/refs/heads/main.zip and extract the folders inside `Resources`
* In `config.json` `enableScriptInBigWorld` to `true`
  * This enables Lua scripts in the main world (scene 3). The server will requrie a bit more resources this way, but quest content will spawn propperly.
  * This currently also leads to some extra gadgets and monsters getting spawned, like the hide and seek barrier
* In `config.json` change `questing` to `true`
  * This will automatically add the intial quests to new users, keep it at false if this is not wanted
  * Older user will need to start the intial quests manually via command `/quest enable`
* Restart the server


