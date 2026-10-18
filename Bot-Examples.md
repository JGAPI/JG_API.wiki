All of these examples use the same `Bot` main class. Only the `EventHandler` differs.

<details>
<summary><h1>Main Class (used by every example)</h1></summary>

```java
public class Bot {
    public static void main(String[] args) {
        try {
            JG_API jg_api = new JG_API.ClientBuilder()
                    .setToken(System.getenv("GUILDED_TOKEN")) // or read it from a config file
                    .addListenerAdapter(new EventHandler())
                    .build();

            jg_api.login(); // Connects to the Guilded gateway
            jg_api.start(); // Starts processing queued RestActions
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```
</details>

<details>
<summary><h1>Ping Pong Bot</h1></summary>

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
        if (content == null) return; // Messages that only contain an embed have no content

        if (content.equalsIgnoreCase("ping")) {
            message.getChannel().sendMessage("pong!").queue();
        }
    }
}
```
</details>

<details>
<summary><h1>Commands with arguments</h1></summary>

```java
public class EventHandler extends ListenerAdapter {
    @Override
    public void onChatMessageCreatedEvent(ChatMessageCreatedEvent event) {
        ChatMessage message = event.getMessage();
        String content = message.getContent();
        if (content == null) return;

        String[] args = content.split(" ");
        if (args.length < 2) return; // Not enough arguments, disregard

        if (args[0].equalsIgnoreCase("+jgapi")) {
            switch (args[1].toLowerCase()) {
                case "help" -> message.reply("This is a help menu for the command... You can use `+jgapi founder`, `+jgapi website` commands as well.").queue();
                case "founder" -> message.reply("This is the founder message. JG_API was founded by Jared and Nathaniel...").queue();
                case "website" -> message.reply("You can find our website here: jgapi.dev").queue();
            }
        }
    }
}
```
</details>

<details>
<summary><h1>Ignoring bots (and yourself)</h1></summary>

A bot that replies to every message will end up replying to itself. Check who wrote the message first:

```java
@Override
public void onChatMessageCreatedEvent(ChatMessageCreatedEvent event) {
    ChatMessage message = event.getMessage();

    // Messages sent by webhooks have no author
    if (message.getCreatedBy() == null) return;

    // Ignore our own messages
    if (message.getCreatedBy().equals(event.getJGAPI().getClientUser().getId())) return;

    // ... handle the message
}
```
</details>

<details>
<summary><h1>Message Deletion</h1></summary>

```java
public class EventHandler extends ListenerAdapter {
    @Override
    public void onChatMessageCreatedEvent(ChatMessageCreatedEvent event) {
        ChatMessage message = event.getMessage();
        String content = message.getContent();
        if (content == null) return;

        if (content.contains("delete me")) {
            message.delete().queue();
        }
    }
}
```
</details>

<details>
<summary><h1>Using consumers for success and failure of RestActions</h1></summary>

```java
public class EventHandler extends ListenerAdapter {
    @Override
    public void onChatMessageCreatedEvent(ChatMessageCreatedEvent event) {
        String content = event.getMessage().getContent();
        if (content == null) return;

        if (content.equalsIgnoreCase("delete")) {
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
See [RestActions](RestActions) and [Error Handling and Rate Limits](Error-Handling-and-Rate-Limits).
</details>

<details>
<summary><h1>Using RestClient methods</h1></summary>

Everything the entities can do is also available on the `RestClient`. Note that the channel id comes first, then the message id.

```java
public class EventHandler extends ListenerAdapter {
    @Override
    public void onChatMessageCreatedEvent(ChatMessageCreatedEvent event) {
        ChatMessage message = event.getMessage();
        String channelId = message.getChannel().getId();
        String messageId = message.getId();

        event.getJGAPI().getRestClient().deleteMessage(channelId, messageId).queue(
           (isDeleted) -> {
               if (isDeleted) System.out.println("The channel message was deleted successfully...");
            }, Throwable::printStackTrace);
    }
}
```

Blocking with `complete()`:
```java
try {
    boolean wasDeleted = event.getJGAPI().getRestClient()
            .deleteMessage(channelId, messageId)
            .complete();
} catch (IOException | RestActionException e) {
    e.printStackTrace();
}
```
</details>

<details>
<summary><h1>Sending an embed</h1></summary>

```java
public class EventHandler extends ListenerAdapter {
    @Override
    public void onChatMessageCreatedEvent(ChatMessageCreatedEvent event) {
        ChatMessage message = event.getMessage();
        if (!"!info".equalsIgnoreCase(message.getContent())) return;

        ChatEmbed embed = new EmbedBuilder()
                .setTitle("JG_API")
                .setDescription("A Java API for Guilded")
                .setColor(0x5865F2)
                .addField("Website", "jgapi.dev", true)
                .setFooter("Powered by JG_API")
                .build();

        message.reply(new ChatEmbed[]{embed}).queue();
    }
}
```
More in [Embeds and Webhooks](Embeds-and-Webhooks).
</details>

<details>
<summary><h1>Welcoming new members</h1></summary>

```java
public class EventHandler extends ListenerAdapter {
    private static final String WELCOME_CHANNEL_ID = "your-channel-id";

    @Override
    public void onTeamMemberJoinedEvent(TeamMemberJoinedEvent event) {
        String name = event.getServerMember().getUser().getName();
        event.getJGAPI().getRestClient()
                .createChannelMessage(WELCOME_CHANNEL_ID, false, false, null, "Welcome to the server, " + name + "!", null)
                .queue();
    }
}
```
</details>

<details>
<summary><h1>Reacting to announcements</h1></summary>

```java
public class EventHandler extends ListenerAdapter {
    @Override
    public void onAnnouncementCreatedEvent(AnnouncementCreatedEvent event) {
        Announcement announcement = event.getAnnouncement();
        System.out.println("New announcement: " + announcement.getTitle());

        announcement.createComment("Thanks for the update!").queue();
    }
}
```
All of the other events are listed on [Events](Events).
</details>
