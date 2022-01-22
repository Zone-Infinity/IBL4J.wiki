# Bot and User Get Methods

Here's how you can fetch ibl data from the api. 

## Getting your bot data

You'll need a `me.infinity.ibl.IBL` instance. If not done already [Initialize it](Initialization.md).

```java
// bot is me.infinity.ibl.data.entities.IBLBot instance.
ibl.getStats(bot -> {
    // Votes
    System.out.println(bot.getAnalytics().getVotes());
    // Short Description
    System.out.println(bot.getShortDescription());
});
```

## Getting any Bots Data

```java
IBL.getBotStats("BOT_ID", bot -> {
    if(!bot.exists()) System.out.println("Bot doesn't exist on the list");

    // Prefix
    System.out.println(bot.getPrefix());
    // Github Link
    System.out.println(bot.getLinks().getGithub());
});
```

<br>

> **NOTE:** See the [Bot Structure][bot-structure] and [Example Structure][bot-example-structure]

## Getting a Users Data

```java
IBL.getUserInfo("USER_ID", user -> {
    if(!user.exists()) System.out.println("Bot doesn't exist on the list");

    // Is a staff or not
    System.out.println(user.isStaff());
    // User's Github
    System.out.println(user.getLinks().getGithub());
});
```

> **NOTE:** See the [User Structure][user-structure] and [Example Structure][user-example-structure]

<br>
<div style="float: left;">

[< Previous<br>Auto Posting Stats](Auto-Posting-Stats.md)
</div>
<div style="float: right; text-align: right;">

[Next ><br>Custom IBL Discord Client](Custom-IBL-Discord-Client.md)
</div>

[bot-structure]:https://guide.infinitybots.gg/docs/api/bots#bot-structure
[bot-example-structure]:https://guide.infinitybots.gg/docs/api/bots#example-structure
[user-structure]:https://guide.infinitybots.gg/docs/api/users#structure
[user-example-structure]:https://guide.infinitybots.gg/docs/api/users#example-structure
