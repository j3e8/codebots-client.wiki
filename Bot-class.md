## Instance Methods
### broadcast(msg)
Posts a message to all the other bots in the match

### log(...args)
Results in a javascript `console.log` in the browser that uploaded the Bot script. Useful for debugging and creating scripts.

### fire(callback)
If the bot has previously called `reload`, this method will create and fire a bullet in the current direction of the tank's barrel.
Returns a Promise. Can be used with optional callback argument instead.

### forward(distance, callback)
Moves the bot forward by the specified distance.
Returns a Promise. Can be used with optional callback argument instead.

### getBarrelRotation(callback)
Returns the barrel's current rotation (in degrees).
Returns a Promise. Can be used with optional callback argument instead.

### getLocation(callback)
Returns the current location of the bot
```
{ x: 41.32, y: 19.342 }
```
Returns a Promise. Can be used with optional callback argument instead.

### getRotation(callback)
Returns the tank's current rotation (in degrees).
Returns a Promise. Can be used with optional callback argument instead.

### reload(callback)
Reloads the tank's cannon so it can fire. The bot must be reloaded between each call to `fire`. It takes 1000ms to reload.

### reverse(distance, callback)
Moves the bot in reverse by the specified distance.
Returns a Promise. Can be used with optional callback argument instead.

### rotate(degrees, callback)
Rotates the bot by the given number of degrees. Since the barrel is attached to the bot, the absolute barrel angle is inherently affected by this operation while the relative angle between the tank and barrel is not.
Returns a Promise. Can be used with optional callback argument instead.

### rotateBarrel(degrees, callback)
Rotates the bot's _barrel_ by the given number of degrees (not the body of the tank).
Returns a Promise. Can be used with optional callback argument instead.

### rotateTo(degrees, callback)
Rotates the bot _to_ the given angle in degrees. Since the barrel is attached to the bot, the absolute barrel angle is inherently affected by this operation while the relative angle between the tank and barrel is not.
Returns a Promise. Can be used with optional callback argument instead.

### rotateBarrelTo(degrees, callback)
Rotates the bot's barrel to the specified angle in degrees (not the body of the tank).
Returns a Promise. Can be used with optional callback argument instead.

### scan(callback)
Performs a scan of the entire arena (takes 400ms to complete). Returns a payload with a current snapshot of all the bots in the match.
```
{
  "bots": [
    {
      "id": "adslkn",
      "location": {
        x: 21.235,
        y: 17.231,
        rotation: 2.139,
        velocity: 0.015
      }
    },
    {
      "id": "syyaso",
      "location": {
        x: 81.377,
        y: 55.110,
        rotation: 2.139,
        velocity: 0.015
      }
    }
  ]
}

`location` `x` and `y` coordinates are between 0 and 100 (the arena's dimensions)
`velocity` is between 0 and 0.015
```

### setColor(color)
Usually called during the `init` phase to optionally set the color of the bot. Valid options for `color` include:
```
GREEN() { return 'green'; }
  static get BLUE() { return 'blue'; }
  static get GRAY() { return 'gray'; }
  static get TAN() { return 'tan'; }
  static get RED() { return 'red'; }
```