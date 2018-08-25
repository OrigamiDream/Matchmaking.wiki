## New matchmaking

Now, let's request a new matchmaking to `processor`.

### Requires
To send the request, you have to follow next step:
```java
Matchmaking matchmaking = Matchmaking.getInstance();
MatchmakingManager manager = matchmaking.getManager("yourChannel");

manager.registerRedis(MatchProcessRequest.MATCH_PROCESS_REQUEST_KEY, MatchProcessRequest.class, null);
manager.registerRedis(MatchProcessResult.MATCH_PROCESS_RESPONSE_KEY, MatchProcessResult.class, new YourResponseHandler());
```
`YourResponseHandler` is your custom callback.

### Create YourResponseHandler
```java
public class YourResponseHandler implements CommandResponse {
    
    @Override
    public void respond(Command command) {
        if(command instanceof MatchProcessResult) {
            MatchProcessResult result = (MatchProcessResult) command;
            
            switch(result.getResult()) {
                case SUCCESS:
                    System.out.println("Result: SUCCESS");
                    System.out.println("MatchID: " + result.getMatchId());
                    System.out.println("ServerID: " + result.getServerId());
                    System.out.println("Address: " + result.getAddress());
                    System.out.println("Port: " + result.getPort());
                    break;
                    
                case FAILURE:
                    System.out.println("Result: FAILURE");
                    break;
    
                case NOT_AVAILABLE:
                    System.out.println("Result: NOT_AVAILABLE");
                    break;
            }
        }
    }
}
```
`processor` will respond after your matchmaking is done with the result.

### Results
- `SUCCESS`: Your matchmaking was successful.
- `FAILURE`: Failed to process your matchmaking.
- `NOT_AVAILABLE`: No available servers to process matchmaking. (Maybe all servers are still be in running.)

### Send a request
Now, you are ready.<br/>
Let's request a new server.
```java
Command command = new MatchProcessRequest(manager.getMatchmakingId(), "matchType");
command.setDestinations("processor");
manager.publishRedis(command);
```
The destination have to be `"processor"` to synchronize the processor.<br/>
Parameter `"matchType"` classificate which type of server will be started.<br/>
Refer [configuration](https://github.com/OrigamiDream/Matchmaking/wiki/Matchmaking-processor#configuration) to know what is `"matchType"`