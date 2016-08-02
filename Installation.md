###Installation

####Option 1: Maven repository 
    *Coming soon*
####Option 2: JAR
  1. Download the [latest release](https://github.com/Alexandeh/Kraken/releases).
  2. Add the JAR to your project.
    + For Eclipse users, see [here](http://stackoverflow.com/questions/11033603/how-to-create-a-jar-with-external-libraries-included-in-eclipse).
    + For IntelliJ users, see [here](http://stackoverflow.com/questions/1051640/correct-way-to-add-external-jars-lib-jar-to-an-intellij-idea-project).

Instantiate Kraken in your onEnable:

  ```java
public void onEnable() {
  //All your other stuff
  new Kraken(this);
}
  
  ```

*That's it! Kraken is ready to go!*