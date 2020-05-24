Right now you need to config this manually.

# How to install this repo:

1. Clone this repository in your home directory
2. Inside your `.bashrc` add an alias for `sm_tools.sh` as `sm`
```bash
alias sm=~/.sourcemod/sm_tools.sh
```
3. Give run access to `~/.sourcemod/sm_tools.sh` : `chmod +x ~/.sourcemod/sm_tools.sh`
4. Inside the `environments` folder set a config file for your game example: `l4d2.env`, the content will contain:
```ini
SSH_PORT=1157
SSH_HOST=123.456.789.123
DEBUG_LOCAL_PATH=/home/alejandro/gameservers/l4d2/serverfiles/left4dead2
DEBUG_REMOTE_USER=l4d2dev
DEBUG_REMOTE_PATH=/home/l4d2dev/serverfiles/left4dead2
PRODUCTION_REMOTE_USER=l4d2production
PRODUCTION_REMOTE_PATH=/home/l4d2production/serverfiles/left4dead2
```
5. Download the version of sourcemod you want to use
6. Unzip the include files inside `~/.sourcemod/include`
7. Unzip the corresponding spcomp to `~/.sourcemod`
8. Give run access to `spcomp`: `chmod +x ~/.sourcemod/spcomp`

# How to use in a plugin

Inside your plugin folder, create a file called: `manifest.json`, the content seems like:
```jsonc
{
  // when you debug your plugins, your plugins will copy to $DEBUG_FOLDER/plugins/<name>
  "name": "my-plugin-name",
  // this config will be used for load the environment file
  "game": "l4d2",
  // full or simple
  "type": "full"
}
```

When to use `full` or `simple`

1. Full: when you need the addons, cfg, models folders etc
![full-plugin-example](https://i.ibb.co/hmkwcpB/full-plugin.jpg)
2. Simple: when you just need to code inside scripting folder
![simple-plugin-example](https://i.ibb.co/8gZ84nx/simple-plugin.jpg)
3. Now you can use the next commands with `sm` inside your plugin folder:
*   `compile`: compile edited/new files (use --all for force all files to compile)
*   `debug`: release to local server
*   `deploy`: release to development server
*   `release`: release to production server
*   `game`: return game detected
*   `methodmapize`: the script will do some regular expression replacements and save the new file in the same directory with .m appended to the file name.
