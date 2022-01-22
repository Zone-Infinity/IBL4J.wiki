# Posting Stats

You'll need a `me.infinity.ibl.IBL` instance. If not done already [Initialize it](Initialization.md).

## Posting only Server Count

```java
ibl.postServerCount(response -> 
    System.out.println(response.getMessage());
);
```

## Posting Stats

```java
ibl.postStats(response -> 
    System.out.println(response.getMessage());
);
```
