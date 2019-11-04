In codebots you create a script to operate a tank in a battle arena and go head-to-head against other players' scripts. Your script will run on the server in a separate thread and cannot access or interfere with other players' or system code.

Creating a bot is as simple as creating a new class that extends the Bot class:

```
class RotateAndRam extends Bot {

  init(id, name) {
    // do something on init
  }

  start() {
    // match start - run your clever algorithm here
  }
}
```

For details about the Bot class (and by extension, literally everything you can do in your script), view the page about the Bot class.