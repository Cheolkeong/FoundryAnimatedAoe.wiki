<details>
<summary><b>A Confession</b></summary>

Before we get started, I want to come clean. In the last chapter I had you grab data and assign them to constants, but it wasn't all necessary. You see, every time you execute a macro, you actually already have access to the token and actor selected by the user (you). I just wanted to make sure you were able to find that data by drilling through the `game` and `canvas` objects, which is going to be an important skill from here on out. You'll still want to set some constants though. You might have a way to get the token and the actor, but you'll still probably want a constant for the `SLOT`, `SHEET_ID`, `SPELL_LIST_ID` and the `SPELL_ID`. If you want to be able to do things without having to select the token or actor, you might still want all the constants. How you use constants and how you use macros is entirely up to you, but I tend to err on the side of being able to reuse as much of the code as possible and only having to change a few constants.
</details>

In this chapter we will be exploring more things you can do with macros, and it is very much a case of "use what you want, disregard the rest." You already have your animations set up, and have all the power afforded to you by JavaScript, so the world is your oyster. There really isn't a particular order to this stuff, but for the sake of learning I will be adding things one at a time and building up.

### Empowered Nth Cast

I mentioned a neat concept in a tutorial last chapter, and have decided to start there. A caster has some special ability where every seventh time they cast a certain spell, it surges with greater power. For this example we are going to make the spell be Burning Hands, and the empowered effect will be that the spell is 15 degrees wider, and we will emphasize the awesomeness by ramping up the volume, tintAlpha, and animation speed/intensity. We'll only have a single light and sound listed in our manifest JSON, with the light object looking like this. Don't forget to set a super incendiary sound!

```js
{
    "t": "l",
    "angle": "90",
    "tintColor": "#ff852b",
    "tintAlpha": 0.65,
    "lightAnimation": {
       "type": "fog",
       "speed": 6,
       "intensity": 6
    }
}
```

Now in our Macro, you'll do things normally with a couple exceptions. At the beginning of your `async` anonymous function, add

```js
if(!actor) {
  return;
}
const SHEET_ID = Object.keys(actor.apps).length && Object.keys(actor.apps)[0];
if(! (actor.apps || actor.apps[SHEET_ID]) {
  ui.notifications.warn('Please open character sheet before using macros.');
  return;
}

actor.data.flags.myCoolStuff = actor.data.flags.myCoolstuff ? actor.data.flags.myCoolstuff : {};
```

<details>
<summary><b> Return, Short Circuiting, Else, !, Ternary</b></summary>

I think we have avoided the `return` [statement](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/return) decently enough, or at least swept it under the rug a bit. It's what causes a function to stop doing stuff, and it's how a function can provide a value to something else. Like this:

```js
let four = 4;
let two = Math.sqrt(four); // a Square Root function that will take in a value and RETURN its square root
```

That first part though, the stopping execution, is core to a concept called short circuiting. We haven't talked about `else` yet either, but when paired with `if`s it can be used to make super complicated branching logic that covers all sorts of mutually exclusive conditions. Feel free to read up on [else](https://www.w3schools.com/js/js_if_else.asp) and conditionals in general here. You could have a function be nothing but a sea of nested `if`s and `else`s but if you do so it can get really tricky to follow the logic and avoid bugs. Enter short circuiting. Instead of putting too much stock in `else`s, short circuiting is the practice of conditionally `return`ing as soon as you know the function should stop. If we don't have an actor for some reason or if we can't find an important data field on an actor, we don't want to continue with the function or else something will break. So instead we safely halt execution with a `return` statement.

Based on the above, you might have already guessed what `!` does. It returns the `true` if the thing following it is falsy, and returns `false` if the thing following it is truthy. It's often referred to as `not` because... that's what it is. Fun fact: you can do `!!` and it actually serves a pretty good purpose. While checking truthy/falsy values is fine and all, sometimes you want your code to explicitly return `true` or `false` instead. A `shouldDisplayActor()` function could just return either `null` or the value of one of the actor's special flags, but the function's purpose is to give you `true` or `false` and `!!` makes that a guaranteed outcome.

Finally we have the [ternary](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Conditional_Operator) operator. I've grown to hate it less over the years, but I still think it takes too much getting used to and doesn't read well. Ternary operators are essentially a more powerful shorthand for quick and dirty `if`/`else` statements.
`return isOdd : 1 ? 2` is essentially the same as

```js
if(isOdd) {
  return 1;
} else { 
  return 2;
}
```

So it might seem a bit silly and cryptic at first, but the power of it really comes into play when assigning values to different object fields or array elements. Unlike `if`/`else`, ternaries can be effortlessly and seamlessly dropped into an assignment of a variable within an object within an object within an array within an object within an array within an array within an array. You would hope you don't have to do that sort of thing super often, but as it _terns_ out, you will. You don't need to fear the ternary operator, just respect it and get to know it. In our case here, we are simply making sure that if the flags object doesn't have our object on it that we create an empty object for use to populate later.
</details>

When we get to our template, we're going to do something a bit different.

```js
const count = actor.getFlag('world', 'castCount') || 0;
const empowered = count && count % 7 === 0; 
const areaOfEffect = await MeasuredTemplate.create({
  t: "cone",
  user: game.user._id,
  x: casterToken.x,
  y: casterToken.y,
  direction: 45,
  angle: empowered ? 115 : 90,
  distance: 15,
  borderColor: "#ff8040",
  fillColor: "#ff8040",
  texture: ""
});
```
We don't normally have to worry about `angle` in our light objects in these macros, but now we'll need to make sure to override it in case we have an empowered spell. In any case, we already said we wanted to mess with the light object's properties, so it's going to need these values in addition to the normal `x/y/rotation`:

```js
{
  angle: areaOfEffect.data.angle,
  tintAlpha: empowered ? 1 : 0.65,
  lightAnimation: {
    intensity: empowered ? 10 : 6,
    speed: empowered ? 10 : 6
  }
}
```

You'll also want to use a similar ternary to override the volume of your sound.
Now we are almost done. After the light(s) and sound(s) are successfully deleted within your hook, go ahead and set/increment the castCount flag.

```js
if(!count) {
  actor.setFlag('world', 'castCount', 1);
} else {
  actor.setFlag('world', 'castCount', count + 1);
}
```

On every 7th cast from this caster, the burning hands animation will be bigger and bolder, with the targeting area being wider as well.

### Metamagic: Widen and Familiar Conduit, Elemental Spell

Metamagic feats are a staple in Pathfinder, and are a perfect use case for the type of thing we are doing. We'll be handling two of them at once for this spell. *Widen* is supposed to make certain spells wider (duh) if they meet special conditions. The rules specifics are something you'll need to keep in mind and reinforce through what you code. Widen will make our spell have a 5ft longer radius. *Conduit Familiar* is pretty simple; it just establishes the caster's familiar as the origin of the spell. Now the player could just drag the template as necessary, and will do it a bit anyway, but we are already doing this much work so we might as well throw them a bone and get them started in the right area.

At the top, add a constant for FAMILIAR_NAME. Near the start of our `async` function, after the short circuiting and before the template is made, we are going to read two flags, and adjust our caster token accordingly.

```js
const widened = !!actor.getFlag('world', 'widenSpellActive');
let casterToken = actor.getFlag('world', 'familiarConduitActive') ? getTokenByName(CASTER_NAME) : getTokenByName(FAMILIAR_NAME);
```

And with that we already finished familiar conduit. We started the spell off at the familiar's coordinates instead of the caster's. Widen will be pretty straightforward as well. Simply add a ternary when creating the template `distance: widened ? 20 : 15,` and be sure to override your light's `dim` and `bright` accordingly. These ternaries might seem to invalidate the use of our JSON config, but I'm _reasonably sure_ that if you do `null` as the last part of the ternary it _should_ just default to whatever was set in the animation manifest.

At this point you should more or less have the hang of it. Maybe the caster has the ability to alter the element of a spell, turning Burning Hands into a miniature Cone of Cold. Easy enough, set up a new flag such as `elementalColdSpellActive`, and if it's true you'll simply swap out a fiery red with an icy blue, and replace the current sound effect with howling icy winds or the sound of shattering crystals. For an added touch you could even change the colors of the template!

But how will we set these flags? With more macros of course! You can create 3 separate macros, each responsible for setting one of the above metamagic flags to `true` and the rest to `false` (because in PF2E only one metamagic effect can apply at a time). In your spell macro hooks, simply finish the hook callback with setting all metamagic flags to `false` regardless of whether the spell was cast or cancelled.

### Slot Management

Magic users can't just cast all their spells all the time. You might not want to force your players to remember to go update their character sheet every time they cast a spell though. Simply add this to your Hook within the `success` block. NOTE: In all likelihood, other systems work a bit differently from PF2E. through console logging and some digging you should be able to do something very similar.

```js
const firstPrepared = Object.values(actor.items.get(SPELL_LIST_ID).data.data.slots[`slot${SLOT}`].prepared).map((spell, index) => {
  return {id : spell.id, expended : spell.expended, index : index};
}).filter((spell)=> {
  return (spell.id === SPELL_ID) && !spell.expended; 
});

if(firstPrepared.length) {
  let indexForUpdate = firstPrepared[0].index;
  actor.apps[SHEET_ID]._setExpendedPreparedSpellSlot(SLOT, indexForUpdate, SPELL_LIST_ID, true);
}
```

If you want to be extra picky, you can check for the spell being prepared on the character sheet by instead moving the `firstPrepared` assignment up to where we keep our other short circuits. If the spell isn't prepared, use `ui.notifications.warn` to let the player know they don't have any more of that spell prepared. I personally prefer to keep the macro available in case there was a mistake and also in case the players want to just mess around for a bit. There's also a nicer way to go about indicating spell availability, which we will cover in the following brief Interlogue!

*Note* I'm aware that I didn't do hardly anything in this chapter for people newer to js. I will likely revisit it, especially if I get feedback about it.