### Configuration

Matchmaking uses JSON as a configuration format.

```json
[
  {
    "matchType": "Skywars",
    "directory": "Matchmaking/Skywars01",
    "command": "sh run.sh"
  },
  {
    "matchType": "Skywars",
    "directory": "Matchmaking/Skywars02",
    "command": "sh run.sh"
  },
  {
    "matchType": "Skywars",
    "directory": "Matchmaking/Skywars03",
    "command": "sh run.sh"
  }
]
```
You can get this sample at [here](https://github.com/OrigamiDream/Matchmaking/blob/master/matchmakings.json)

`"matchType"` a key to classificate matchmaking-able servers<br/>
`"directory"` is a location of your server (Bukkit, Spigot, etc.)<br/>
Obviously, `"directory"` is being wrapped with Java native file API, this also supports **NAS**<br/>
`"command"` is a command to launch your server in `"directory"`<br/>
**DO NOT set `"command"` which executes server directly. (like `java -jar Bukkit.jar`)<br/>**

### Requires

Each servers **HAVE TO** contains MatchmakingLoader plugin in their plugins folder.<br/>
You can compile the plugin by following [this](https://github.com/OrigamiDream/Matchmaking/wiki#compile).

The plugin sends Loading/Unloading message to matchmaking processor.

### Run matchmaking processor
```shell
java -jar matchmaking-processor.jar
```
The processor have to be **ONLINE** always.