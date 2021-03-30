## Event Methods
### init(id, name)
Called when the bot is initialized. This method is useful to get your bot's assigned id.

### start()
Called one time when the match starts.

### onDied(bot, bullet)
Called when you die. The bot argument represents the state of the bot that killed you at that moment. The bullet (if any) represents the state of the final bullet that did you in.

### onHit(bot, bullet)
Called whenever one of this bot's bullets hits another bot. The bot and bullet objects provided represent the respective states of the hit bot and bullet at the time of impact

### onKill(bot, bullet)
Called whenever you kill another bot. The bot argument represents the state of the bot you killed at the time of destroying it. The bullet (if any) represents the final state of the bullet that did the deed.

### onShot(bot, bullet)
Called whenever your bot is shot by a bullet. The bot object provided represents the state of the bot that shot you. The bullet object provided represents the state of the bullet at the time of impact.

### onCrash(bot)
Called whenever the bot collides with another bot. The bot object provided represents the state of the other bot at the time of impact

### onWallBump()
Called whenever the bot collides with a wall in the arena

### end()
Called one time when the match ends.

## Other Instance Methods
### broadcast(msg)
Posts a message to all the other bots in the match

### log(...args)
Results in a javascript `console.log` in the browser that uploaded the Bot script. Useful for debugging and creating scripts.

### fire()
If the bot has previously called `reload`, this method will create and fire a bullet in the current direction of the tank's barrel.
Returns a Promise.

### forward(distance)
Moves the bot forward by the specified distance.
Returns a Promise.

### getBarrelRotation()
Returns the barrel's current rotation (in degrees).
Returns a Promise.

### getLocation()
Returns the current location of the bot
```
{ x: 41.32, y: 19.342 }
```
Returns a Promise.

### getRotation()
Returns the tank's current rotation (in degrees).
Returns a Promise.

### getStatus()
Returns the tank's current status via Promise.
```
{
      id: 1351,
      name: "M bot",
      width: 3,
      height: 3.4054,
      location: 23.199,
      rotation: 270,
      barrel: {
        height: 1.541,
        length: 2.2,
        width: 4.865,
        rotation: 25,
        rotationVelocityPerMs: 0.515, // degrees per ms
        maxRotationVelocityPerMs: 0.515,
      },
      color: "gray",
      hp: 53,
      alive: true,
      seized: false,
      maxHp: 100,
      velocityPerMs: 0.015,
      maxVelocityPerMs: 0.015,
      rotationVelocityPerMs: 0.023,
      maxRotationVelocityPerMs: 0.023,
      reloadTimeInMs: 1000,
      scanDurationInMs: 400,
    }
```

### reload()
Reloads the tank's cannon so it can fire. The bot must be reloaded between each call to `fire`. It takes 1000ms to reload.

### reverse(distance)
Moves the bot in reverse by the specified distance.
Returns a Promise.

### rotate(degrees)
Rotates the bot by the given number of degrees. Since the barrel is attached to the bot, the absolute barrel angle is inherently affected by this operation while the relative angle between the tank and barrel is not.
Returns a Promise.

### rotateBarrel(degrees)
Rotates the bot's _barrel_ by the given number of degrees (not the body of the tank).
Returns a Promise.

### rotateTo(degrees)
Rotates the bot _to_ the given angle in degrees. Since the barrel is attached to the bot, the absolute barrel angle is inherently affected by this operation while the relative angle between the tank and barrel is not.
Returns a Promise.

### rotateBarrelTo(degrees)
Rotates the bot's barrel to the specified angle in degrees (not the body of the tank).
Returns a Promise.

### scan()
Performs a scan of the entire arena (takes 400ms to complete). Returns a payload with a current snapshot of all the bots in the match.
```
{
  "bots": [
    {
      "id": "adslkn",
      "name": "Pinkie Pie",
      "hp": 100,
      "location": {
        x: 21.235,
        y: 17.231,
      },
      "rotation": 270,
      "barrelRotation": 90,
      "velocity": 0.015,
      "alive": true
    },
    {
      "id": "syyaso",
      "name": "Deadly Joe",
      "hp": 42,
      "location": {
        x: 81.377,
        y: 55.110,
      },
      "rotation": 330,
      "barrelRotation": 19,
      "velocity": 0,
      "alive": false
    }
  ]
}

`location` `x` and `y` coordinates are between 0 and 100 (the arena's dimensions)
`velocity` is between 0 and 0.015
```

### setColor(color)
Usually called during the `init` phase to optionally set the color of the bot. `color` should be a string from a static property of the Bot class. Valid options include: `Bot.GREEN`, `Bot.BLUE`, `Bot.GRAY`, `Bot.TAN`, `Bot.Red`.

### stop()
Stops bot movement. Specifically, it cancels any `forward()` and `reverse()` instructions the bot is executing.

### stopBarrelRotation()
Stops the bot's barrel rotation. Specifically, it cancels any `rotateBarrel()` and `rotateBarrelTo()` instructions the bot is executing.

### stopRotation()
Stops bot rotation. Specifically, it cancels any `rotate()` and `rotateTo()` instructions the bot is executing.