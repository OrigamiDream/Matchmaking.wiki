You can make a new command to send:
```java
public class NewHandler extends Command implements CommandResponse {
    
    private final String myHandlerName;
    private final String myMessage;
    
    public NewHandler(String myHandlerName, String myMessage) {
        this.myHandlerName = myHandlerName;
        this.myMessage = myMessage;
    }
    
    public String getMyHandlerName() {
        return myHandlerName;
    }
    
    public String getMyMessage() {
        return myMessage;
    }
    
    @Override
    public void respond(Command command) {
        if(command instanceof NewHandler) {
            NewHandler newHandler = (NewHandler) command;
            System.out.println(newHandler.getMyHandlerName());
            System.out.println(newHandler.getMyMessage());
        }
    }
}
```

To publish/receive your command, you have to register the command.
```java
matchmakingManager.registerRedis("commandKey", NewHandler.class);
```
**CAUTION!!** <br/>
`commandKey` is a unique value. <br/>
Therefore cannot be duplicated other else in same channel

You have to publish the command to send it to other channel.
```java
NewHandler newHandler = new NewHandler("my handler name", "my message");
newHandler.setDestinations("otherChannel");
newManager.publishRedis(newHandler);
```

You can see details about this guide at [here](https://github.com/OrigamiDream/Matchmaking/blob/master/example/src/main/java/av/is/matchmaking/example/NewHandlerRegistration.java)