[![Build Status](https://travis-ci.org/OrigamiDream/Matchmaking.svg?branch=master)](https://travis-ci.org/OrigamiDream/Matchmaking) [![](https://jitpack.io/v/OrigamiDream/Matchmaking.svg)](https://jitpack.io/#OrigamiDream/Matchmaking)
[![](https://img.shields.io/github/license/mashape/apistatus.svg)](https://github.com/OrigamiDream/Matchmaking/blob/master/LICENSE)


Welcome to **Matchmaking Wiki**!

This is a simple Matchmaking Framework for Minecraft/JVM-Environment projects.
Provides launching/suspending specific identified servers using Redis.

### Requires
- Redis
- Java 8

### Compile

This project uses Maven as a build management.

To compile the sources to **Plugins** and **Executable jars,** follow next Maven command.
```maven
./mvnw clean install
```
Windows:
```maven
./mvnw.cmd clean install
```

You can file the result at `/target` folder from each of modules.

### Guideline/How to use
- [Basic tutorial](https://github.com/OrigamiDream/Matchmaking/wiki/Basic-tutorial)
- [Redis command](https://github.com/OrigamiDream/Matchmaking/wiki/Redis-command)
- [Matchmaking processor](https://github.com/OrigamiDream/Matchmaking/wiki/Matchmaking-processor)
- [New matchmaking](https://github.com/OrigamiDream/Matchmaking/wiki/New-matchmaking)
- [MatchmakingLoader](https://github.com/OrigamiDream/Matchmaking/wiki/MatchmakingLoader) Plugin