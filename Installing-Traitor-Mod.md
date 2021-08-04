## Instructions
1. Follow this [guide](https://github.com/evilfactory/Barotrauma-lua-attempt/wiki/Installing-Lua-For-Barotrauma) first if you haven't
2. Download [Latest version of the Traitor Mod](https://github.com/evilfactory/Traitor-Mod/releases/download/v1.1/traitormod.zip)
3. Extract the zip file into the Mods folder of barotrauma_lua

![](https://cdn.discordapp.com/attachments/799752463619325968/870009646000271400/unknown.png)

4. Done! Now run Barotrauma.exe to run the modded game

### Extra

If the mod keeps deleting itself, delete the file filelist.xml, it should fix it.
You may want to copy the configuration files from your old game so you don't loose your ban list and server configuration.

## Configuration
You may want to change some settings of the Traitor Mod, you can do that by opening the file `Mods/traitormod/Lua/traitorconfig.lua` in your favorite text editor and editing it

When Infiltration is enabled, it uses the respawn shuttle to spawn the traitors,
disabling the respawn shuttle will lead to a warning being displayed in chat every round,
and will ignore the infiltration round.

if you want respawn shuttles, set
`config.infiltrationEnabled = false`
to
`config.infiltrationEnabled = false`

