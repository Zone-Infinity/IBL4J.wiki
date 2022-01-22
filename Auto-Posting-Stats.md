# Auto Posting Stats

You'll need a `me.infinity.ibl.IBL` instance. If not done already [Initialize it](Initialization.md).<br>

Auto Post methods should be called in your `onReady()` method.

## Posting every 5 minutes

```java
// If you already have an executor you can set it here.
ibl.autoPostStats(Executors.newSingleThreadScheduledExecutor(), response -> {
    System.out.println(response.getMessage());
});
```

## Posting every `delay` milliseconds

```java
// Make sure the delay is more than 100000 for handling rate limits
// 300000 milliseconds is 5 minutes ;)
ibl.autoPostStats(Executors.newSingleThreadScheduledExecutor(), 300000, response -> {
    System.out.println(response.getMessage());
});
```

## Posting every `delay` per `timeunit`
```java
// Make sure it's more than 5 minutes
ibl.autoPostStats(Executors.newSingleThreadScheduledExecutor(), 5, TimeUnit.MINUTES, response -> {
    System.out.println(response.getMessage());
});
```

<br>
<div style="float: left;">

[< Previous<br>Posting Stats](Posting-Stats.md)
</div>
<div style="float: right; text-align: right;">

[Next ><br>Bot and User Get Methods](Bot-and-User-Get-Methods.md)
</div>
