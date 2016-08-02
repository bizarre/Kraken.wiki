In this example, text is placed in the top left corner every 4 ticks with a random color before it.
``` java
@EventHandler
public void onPlayerTabCreateEvent(PlayerTabCreateEvent event) {
    PlayerTab playerTab = event.getPlayerTab();

    ArrayList<ChatColor> colorArrayList = new ArrayList<>(Arrays.asList(ChatColor.values()));
    Random random = new Random();

    new BukkitRunnable() {
        public void run() {
            playerTab.getByPosition(0, 0).text(colorArrayList.get(random.nextInt(colorArrayList.size())) + "Random text").send();
        }
    }.runTaskTimer(this, 4L, 4L);
}
```

####Result
![result](https://i.gyazo.com/e5f7437f9309f4d7c305b3c5fa218c97.gif)