You have to configure servers to get information from [here](https://github.com/OrigamiDream/Matchmaking/wiki/New-matchmaking).

### Requires
- matchmaking-loader.jar

You can get the plugin by compile the sources.<br/>
Guide: [Compile](https://github.com/OrigamiDream/Matchmaking/wiki#compile)

Once run the server with the plugins, `matchmaking.properties` file would be generated in your server folder.

```properties
#Auto-generated default matchmaking properties
address=127.0.0.1
port=25565
matchType=Unknown
serverName=TEST_01
```

Set your server address, port, matchType and serverName.<br/>
**CAUSION!! address and port is not be synchornized with `server.properties` automatically.<br/>
You have to synchronize the configuration manually.**

Still don't know what is `matchType`?<br/>
See this: [configuration](https://github.com/OrigamiDream/Matchmaking/wiki/Matchmaking-processor#configuration)