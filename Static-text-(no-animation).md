###Static text (no animation)
In this example, text is simply placed in the top left corner of the tab list (0, 0).
``` java
@EventHandler
public void onPlayerTabCreateEvent(PlayerTabCreateEvent event) {
    PlayerTab playerTab = event.getPlayerTab();

    playerTab.getByPosition(0, 0).text("Static Text").send();
}
```

####Result
![result](https://i.gyazo.com/3ca29baf4bce8d9402885a954b7dbcd6.png)