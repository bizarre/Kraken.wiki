In this example, a long piece of text in placed in the top left corner and "scrolled" so that it can be read.
```java
@EventHandler
public void onPlayerTabCreateEvent(PlayerTabCreateEvent event) {
    PlayerTab playerTab = event.getPlayerTab();

    String[] string = {"This is a long motherfucking piece of text do you believe me?"};
    int[] pos = {0};

    new BukkitRunnable() {
        public void run() {
            playerTab.getByPosition(0, 0).text(string[0].substring(pos[0], string[0].length() < 16 + pos[0] ? string[0].length() : 16 + pos[0])).send();
            pos[0] += 1;
            if (pos[0] >= string[0].length()) {
                pos[0] = 0;
            }
        }
    }.runTaskTimer(this, 2L, 2L);
}
```

####Result
![result](https://i.gyazo.com/de7af23fec43e38bb175df3c4d6d884b.gif)