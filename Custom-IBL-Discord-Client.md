# Custom IBL Discord Client

Make a class extending `me.infinity.ibl.data.IBLDiscordClient`.

The `Library` Class should be the class in which you can get the server and shard count. (Including the ID too).
```java
class CustomClient extends IBLDiscordClient<Library> {
    public CustomClient(Library discordApi) {
        super(discordApi);
    }

    @Override
    public String getId() {
        return discordApi.getId();
    }

    @Override
    public long getGuildCount() {
        return discordApi.getServerCount();
    }

    @Override
    public int getShardCount() {
        return discordApi.getShardCount();
    }
}
```

Then You can initialize the `IBLDiscordClient`.

```java
IBLDiscordClient discordClient = new CustomClient(library);
```

<br>
<div style="float: left;">

[< Previous<br>Bot and User Get Methods](Bot-and-User-Get-Methods.md)
</div>