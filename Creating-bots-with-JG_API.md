# Step 1: Getting your bot token from Guilded
TBD
# Step 2: Creating the JG_API instance
```java
public class Bot {
    public static JG_API jg_api;

    public static void main(String[] args) {
        try {
            jg_api = new JG_API.ClientBuilder()
                    .setParentServerId(ConfigManager.getInstance().getProperty("GUILDED_SERVER_ID"))
                    .setToken(ConfigManager.getInstance().getProperty("GUILDED_TOKEN"))
                    .addListenerAdapter(new EventHandler())
                    .build();

            jg_api.login();
            jg_api.start();
        } catch (Exception e) {
            e.printStackTrace();
        }

    }
}
```
# Step 3: Creating an event handler
TBD
# Step 4: Register the event handler
TBD
# Step 5: Executing RestClient methods via the queue
TBD
# Step 6: Executing RestClient methods via completion