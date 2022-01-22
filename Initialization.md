# Initialization

## IBL Setup

You'll have to initialize the [`discordClient`](#discord-client-setup) too.

```java
IBL ibl = new IBLBuilder(discordClient, "IBL_TOKEN");
```

## Discord Client Setup

### JDA Setup

You'll have to import the `ibl-jda` module for this.

```java
// jda is the net.dv8tion.jda.api.JDA instance of your bot.
IBLDiscordClient discordClient = new JDAClient(jda);
```

### Discord4J Setup

You'll have to import the `ibl-discord4j` module for this.

```java
// gatewayDiscordClient is the discord4j.core.GatewayDiscordClient instance of your bot.
IBLDiscordClient discordClient = new JDAClient(gatewayDiscordClient);
```

## Javacord Setup

You'll have to import the `ibl-javacord` module for this.

```java
// discordApi is the org.javacord.api.DiscordApi instance of your bot.
IBLDiscordClient discordClient = new JDAClient(discordApi);
```

## Other/Custom Library Setup

Example of other or Custom Library [IBLDiscordClient](Custom-IBL-Discord-Client.md).

<br>
<div style="float: left;">

[< Previous<br>Installation](Installation.md)
</div>
<div style="float: right; text-align: right;">

[Next ><br>Posting Stats](Posting-Stats.md)
</div>