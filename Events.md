# Events

Extend `ListenerAdapter` and override the methods of the events you care about. Every event gives you `getJGAPI()` and `getServerId()`, plus the properties listed below.

```java
public class MyListener extends ListenerAdapter {
    @Override
    public void onChatMessageCreatedEvent(ChatMessageCreatedEvent event) {
        System.out.println(event.getMessage().getContent());
    }
}
```

Each `ListenerAdapter` is called in the order it was added to the `ClientBuilder`. An exception thrown by one listener is printed and does not stop the other listeners.

## Library Events

| Method | Event | Properties |
|--------|-------|------------|
| `onReadyEvent` | `ReadyEvent` | - |
| `onServerAddedEvent` | `ServerAddedEvent` | - |
| `onServerRemovedEvent` | `ServerRemovedEvent` | - |

## ChatMessage Events

| Method | Event | Properties |
|--------|-------|------------|
| `onChatMessageCreatedEvent` | `ChatMessageCreatedEvent` | `getMessage()` |
| `onChatMessageDeletedEvent` | `ChatMessageDeletedEvent` | `getMessage()` |
| `onChatMessageUpdatedEvent` | `ChatMessageUpdatedEvent` | `getMessage()` |

## TeamMember Events

| Method | Event | Properties |
|--------|-------|------------|
| `onTeamMemberJoinedEvent` | `TeamMemberJoinedEvent` | `getServerMember()` |
| `onTeamMemberRemovedEvent` | `TeamMemberRemovedEvent` | `getUserId()`, `isKick()`, `isBan()` |
| `onTeamMemberUpdatedEvent` | `TeamMemberUpdatedEvent` | `getUserInfo()` |
| `onTeamMemberBannedEvent` | `TeamMemberBannedEvent` | `getServerMemberBan()` |
| `onTeamMemberUnbannedEvent` | `TeamMemberUnbannedEvent` | `getServerMemberBan()` |
| `onTeamRolesUpdatedEvent` | `TeamRolesUpdatedEvent` | `getMemberRoleIds()` |

## TeamChannel Events

| Method | Event | Properties |
|--------|-------|------------|
| `onTeamChannelCreatedEvent` | `TeamChannelCreatedEvent` | - |
| `onTeamChannelUpdatedEvent` | `TeamChannelUpdatedEvent` | - |
| `onTeamChannelDeletedEvent` | `TeamChannelDeletedEvent` | - |
| `onChannelMessageReactionCreatedEvent` | `ChannelMessageReactionCreatedEvent` | `getChannelReaction()` |
| `onChannelMessageReactionDeletedEvent` | `ChannelMessageReactionDeletedEvent` | `getChannelReaction()` |

## TeamWebhook Events

| Method | Event | Properties |
|--------|-------|------------|
| `onTeamWebhookCreatedEvent` | `TeamWebhookCreatedEvent` | `getWebhook()` |
| `onTeamWebhookUpdatedEvent` | `TeamWebhookUpdatedEvent` | `getWebhook()` |

## Doc Events

| Method | Event | Properties |
|--------|-------|------------|
| `onDocCreatedEvent` | `DocCreatedEvent` | `getDoc()` |
| `onDocUpdatedEvent` | `DocUpdatedEvent` | `getDoc()` |
| `onDocDeletedEvent` | `DocDeletedEvent` | `getDoc()` |

## ListItem Events

| Method | Event | Properties |
|--------|-------|------------|
| `onListItemCreatedEvent` | `ListItemCreatedEvent` | `getListItem()` |
| `onListItemUpdatedEvent` | `ListItemUpdatedEvent` | `getListItem()` |
| `onListItemDeletedEvent` | `ListItemDeletedEvent` | `getListItem()` |
| `onListItemCompletedEvent` | `ListItemCompletedEvent` | `getListItem()` |
| `onListItemUncompletedEvent` | `ListItemUncompletedEvent` | `getListItem()` |

## Calendar Events

| Method | Event | Properties |
|--------|-------|------------|
| `onCalendarEventCreatedEvent` | `CalendarEventCreatedEvent` | `getCalendarEvent()` |
| `onCalendarEventUpdatedEvent` | `CalendarEventUpdatedEvent` | `getCalendarEvent()` |
| `onCalendarEventDeletedEvent` | `CalendarEventDeletedEvent` | `getCalendarEvent()` |
| `onCalendarEventRsvpUpdatedEvent` | `CalendarEventRsvpUpdatedEvent` | `getCalendarEventRsvp()` |
| `onCalendarEventRsvpManyUpdatedEvent` | `CalendarEventRsvpManyUpdatedEvent` | `getCalendarEventRsvps()` |
| `onCalendarEventRsvpDeletedEvent` | `CalendarEventRsvpDeletedEvent` | `getCalendarEventRsvp()` |

## Forum Events

| Method | Event | Properties |
|--------|-------|------------|
| `onForumTopicCreatedEvent` | `ForumTopicCreatedEvent` | `getForumTopic()` |
| `onForumTopicUpdatedEvent` | `ForumTopicUpdatedEvent` | `getForumTopic()` |
| `onForumTopicDeletedEvent` | `ForumTopicDeletedEvent` | `getForumTopic()` |
| `onForumTopicPinnedEvent` | `ForumTopicPinnedEvent` | `getForumTopic()` |
| `onForumTopicUnpinnedEvent` | `ForumTopicUnpinnedEvent` | `getForumTopic()` |
| `onForumTopicLockedEvent` | `ForumTopicLockedEvent` | `getForumTopic()` |
| `onForumTopicUnlockedEvent` | `ForumTopicUnlockedEvent` | `getForumTopic()` |
| `onForumTopicCommentCreatedEvent` | `ForumTopicCommentCreatedEvent` | `getForumTopicComment()` |
| `onForumTopicCommentUpdatedEvent` | `ForumTopicCommentUpdatedEvent` | `getForumTopicComment()` |
| `onForumTopicCommentDeletedEvent` | `ForumTopicCommentDeletedEvent` | `getForumTopicComment()` |

## Calendar Event Comment Events

| Method | Event | Properties |
|--------|-------|------------|
| `onCalendarEventCommentCreatedEvent` | `CalendarEventCommentCreatedEvent` | `getCalendarEventComment()` |
| `onCalendarEventCommentUpdatedEvent` | `CalendarEventCommentUpdatedEvent` | `getCalendarEventComment()` |
| `onCalendarEventCommentDeletedEvent` | `CalendarEventCommentDeletedEvent` | `getCalendarEventComment()` |

## Doc Comment Events

| Method | Event | Properties |
|--------|-------|------------|
| `onDocCommentCreatedEvent` | `DocCommentCreatedEvent` | `getDocComment()` |
| `onDocCommentUpdatedEvent` | `DocCommentUpdatedEvent` | `getDocComment()` |
| `onDocCommentDeletedEvent` | `DocCommentDeletedEvent` | `getDocComment()` |

## Announcement Events

| Method | Event | Properties |
|--------|-------|------------|
| `onAnnouncementCreatedEvent` | `AnnouncementCreatedEvent` | `getAnnouncement()` |
| `onAnnouncementUpdatedEvent` | `AnnouncementUpdatedEvent` | `getAnnouncement()` |
| `onAnnouncementDeletedEvent` | `AnnouncementDeletedEvent` | `getAnnouncement()` |
| `onAnnouncementCommentCreatedEvent` | `AnnouncementCommentCreatedEvent` | `getAnnouncementComment()` |
| `onAnnouncementCommentUpdatedEvent` | `AnnouncementCommentUpdatedEvent` | `getAnnouncementComment()` |
| `onAnnouncementCommentDeletedEvent` | `AnnouncementCommentDeletedEvent` | `getAnnouncementComment()` |

## Notes

- `ReadyEvent` is fired once, after the gateway welcomed the bot. It is *not* fired again when the connection is re-established.
- `ServerAddedEvent` / `ServerRemovedEvent` are fired when the bot itself joins / leaves a server, in which case no `TeamMemberJoinedEvent` / `TeamMemberRemovedEvent` is fired for it.
- The message of a `ChatMessageDeletedEvent` only carries its ids and `getDeletedAt()`; the other properties (content, author, ...) are `null`.
- The gateway connection reconnects automatically and asks Guilded to replay the events that were missed.
