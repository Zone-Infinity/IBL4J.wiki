# Webhooks

You'll need to import `ibl-webhooks` dependency to use this.


## Making IBLWebhook Instance
```java
// TOKEN is the Secret or Auth Secret you put in the bot webhook page 
IBLWebhook webhook = new IBLWebhook("TOKEN")
webhook.start();
```

## Adding Event Listener

```java
webhook.addEventListener(voteEvent -> {
    System.out.println(voteEvent.getUserName() + " has Voted!");
});
```

```java
public class VoteListener implements EventListener {
    public void onIBLVote(IBLVoteEvent event) {
        System.out.println(event.getUserName() + " has Voted!");
    }
}

webhook.addEventListener(new VoteListener());
```
