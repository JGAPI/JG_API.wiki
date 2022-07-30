<details>
<summary><h1>Ping Pong Bot</h1></summary>

## Main Class
```java
public class Bot {
    private static JG_API jg_api;

    public static void main(String[] args) {
        try {
            jg_api = new JG_API.ClientBuilder()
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
## EventHandler
```java
public class EventHandler extends ListenerAdapter {
    @Override
    public void onReadyEvent(ReadyEvent event) {
        System.out.println(event.getJGAPI().getClientUser().getName() + " is now ready!");
    }

    @Override
    public void onChatMessageCreatedEvent(ChatMessageCreatedEvent event) {
        ChatMessage message = event.getMessage();
        String content = message.getContent();
        String[] args = content.split(" ");
        if (args.length < 1) return; // It's not enough arguments, disregard
        String command = args[0];

        if (command.equalsIgnoreCase("ping")) {
            message.getChannel().sendMessage("pong!").queue();
        }
    }
}
```
</details>

<details>
<summary><h1>Commands with arguments</h1></summary>

## Main Class
```java
public class Bot {
    private static JG_API jg_api;

    public static void main(String[] args) {
        try {
            jg_api = new JG_API.ClientBuilder()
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
## EventHandler
```java
public class EventHandler extends ListenerAdapter {
    @Override
    public void onReadyEvent(ReadyEvent event) {
        System.out.println(event.getJGAPI().getClientUser().getName() + " is now ready!");
    }

    @Override
    public void onChatMessageCreatedEvent(ChatMessageCreatedEvent event) {
        ChatMessage message = event.getMessage();
        String content = message.getContent();
        String[] args = content.split(" ");
        if (args.length < 1) return; // It's not enough arguments, disregard
        String command = args[0];

        if (command.equalsIgnoreCase("+jgapi")) {
            if (args[1].equalsIgnoresCase("help")) {
                message.getChannel().sendMessage("This is a help menu for the command... You can use `+jgapi founder`, `+jgapi website` commands as well.").queue();
            }
            if (args[1].equalsIgnoresCase("founder")) {
                message.getChannel().sendMessage("This is the founder message. JG_API was founded by Jared and Nathaniel...").queue();
            }
            if (args[1].equalsIgnoresCase("website")) {
                message.getChannel().sendMessage("You can find our website here: jgapi.dev").queue();
            }
        }
    }
}
```
</details>

<details>
<summary><h1>Message Deletion</h1></summary>

## Main Class
```java
public class Bot {
    private static JG_API jg_api;

    public static void main(String[] args) {
        try {
            jg_api = new JG_API.ClientBuilder()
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
## EventHandler
```java
public class EventHandler extends ListenerAdapter {
    @Override
    public void onReadyEvent(ReadyEvent event) {
        System.out.println(event.getJGAPI().getClientUser().getName() + " is now ready!");
    }

    @Override
    public void onChatMessageCreatedEvent(ChatMessageCreatedEvent event) {
        ChatMessage message = event.getMessage();
        String content = message.getContent();

        if (content.contains("delete")) {
            message.getChannel().delete().queue();
        }
    }
}
```
</details>

<details>
<summary><h1>Using consumers for success and failure of RestActions</h1></summary>

## Main Class
```java
public class Bot {
    private static JG_API jg_api;

    public static void main(String[] args) {
        try {
            jg_api = new JG_API.ClientBuilder()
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
## EventHandler
```java
public class EventHandler extends ListenerAdapter {
    @Override
    public void onReadyEvent(ReadyEvent event) {
        System.out.println(event.getJGAPI().getClientUser().getName() + " is now ready!");
    }

    @Override
    public void onChatMessageCreatedEvent(ChatMessageCreatedEvent event) {
        ChatMessage message = event.getMessage();
        String content = message.getContent();
        String[] args = content.split(" ");
        if (args.length < 1) return; // It's not enough arguments, disregard
        String command = args[0];

        if (command.equalsIgnoreCase("delete")) {
            event.getMessage().delete().queue(
                (isDeleted) -> { // SUCCESS BLOCK
                    if (isDeleted) { 
                        System.out.println("The channel message was deleted successfully...");
                    }
                }, // END SUCCESS BLOCK
                Throwable::printStackTrace // FAILURE
           );
        }
    }
}
```
</details>

<details>
<summary><h1>Using RestClient methods</h1></summary>

## Main Class
```java
public class Bot {
    private static JG_API jg_api;

    public static void main(String[] args) {
        try {
            jg_api = new JG_API.ClientBuilder()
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
## EventHandler
```java
public class EventHandler extends ListenerAdapter {
    @Override
    public void onReadyEvent(ReadyEvent event) {
        System.out.println(event.getJGAPI().getClientUser().getName() + " is now ready!");
    }

    @Override
    public void onChatMessageCreatedEvent(ChatMessageCreatedEvent event) throws IOException, RestActionException {
        ChatMessage message = event.getMessage();
        String messageId = message.getId();
        String channelId = message.getChannel().getId();
        event.getJGAPI().getRestClient().deleteMessage(messageId, channelId).queue(
           (isDeleted) -> {
               if (isDeleted) System.out.println("The channel message was deleted successfully..."); 
            }, Throwable::printStackTrace);
    }
}
```
</details>
