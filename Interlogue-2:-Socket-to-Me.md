So you've got a handle on making these animation macros, and are ready to make them actually work for players. This is actually a pretty simple solution.
Where you would normally invoke:

```js
Hooks.call('animateAoe', manifestKey, stateAnimation);
```

Instead invoke:

```js
game.socket.emit('module.animated-aoe', {
      op: 'animate',
      user: game.user.id,
      manifestKey: manifestKey,
      stateAnimation: stateAnimation
    })
```

[Sockets](https://socket.io/docs/client-api/) are an interface used for users to send data to each other and to the game, and - like with Hooks - there is a `game.socket.on` for handling certain socket events. Behind the scenes, AnimatedAoe listens for certain sockets, and when the GM receives sockets like the one above, it simply invokes a corresponding `Hooks.call()`. Routing player requests through the GM this way is pretty cool, but not something you want to be doing all the time for every use case. For macros meant to be used by the GM, simply invoke `Hooks.call()` normally.

Note that if you are trying to test this out alone, you'll need to be logged in twice simultaneously: once as GM, and the other as the player. The socket has to be received by a GM user, which isn't possible unless the GM is online. My recommendation for keeping things simple is to temporarily give the player GM privileges/permissions while working on and testing out your macros. Then retract the permissions and do a final test before the next play session.