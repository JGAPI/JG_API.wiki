# What is this library based on?
> Much of this library's style was based off the very popular Java library made for the Discord platform known as JDA (https://github.com/DV8FromTheWorld/JDA). 

# Can I use JG_API commercially?
> Yes, you can use `JG_API` commercially. `JG_API` is licensed under the `GNU General Public License v3.0` (https://www.gnu.org/licenses/gpl-3.0.en.html). However, please keep in mind that this license can change at any time. We don't have any plans to change this license currently, but the future can change.

# What are the dependencies for JG_API?
> All of the dependencies for JG_API can be found within the code itself or within the `pom.xml` file. Currently only `org.json` is depended on from Maven. As time goes on more dependencies may be added to avoid reinvention of the wheel.

# What do I do if I find an issue/bug?
> If you find an issue/bug, please use GitHub's issue tracker and report it here: 

https://github.com/JGAPI/JG_API/issues

# Can I contribute to JG_API?
> Of course you can contribute to `JG_API`! We are always looking for new contributors to help better the API. Please make sure to fork and star the project, then make a pull request with your changes so they can be reviewed and hopefully even merged in...!

# Which Java version do I need?
> Java 17 or newer. See [Installation](Installation).

# Why is `message.getContent()` null?
> Messages that only consist of embeds, and some messages created by webhooks, have no content. Always check for `null` before using the content of a message.

# Does the bot reconnect if the connection drops?
> Yes. The gateway connection is re-established automatically with an increasing delay, and Guilded replays the events that were missed. See [Error Handling and Rate Limits](Error-Handling-and-Rate-Limits#gateway-disconnects).

# What is the difference between `queue()`, `complete()` and `submit()`?
> See [RestActions](RestActions).

# Why does my bot reply to itself?
> Check `message.getCreatedBy()` against `getJGAPI().getClientUser().getId()`, see [Bot Examples](Bot-Examples).

# Which Guilded features are supported?
> Messages, reactions, channels, forums, docs, list items, calendar events, announcements, comments, members, roles, bans, XP, social links, webhooks and emotes, together with all of their gateway events. See [Supported Endpoints](Supported-Endpoints) and [Events](Events).
