You can register a new channel and get objects by following code:
```java
MatchmakingManager matchmakingManager = Matchmaking.getInstance().getManager("myChannel");
```

You can get collection of registered Matchmaking channels by:
```java
Collection<MatchmakingManager> managers = Matchmaking.getInstance().getManagers();
```

### Connect to Redis
Basically, the framework provides default master/slave connections.
This is defined as a constant.
```java
Matchmaking.DEFAULT_WRITE_CONNECTION
Matchmaking.DEFAULT_READ_CONNECTION
```

Or you can add a new connection manually.
```java
matchmakingManager.registerConnection(new SimpleRedisConnection(RedisType.MASTER, "newName", "127.0.0.1", 6379));
```