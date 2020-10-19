<details>
<summary><b>A Confession</b></summary>

Before we get started, I want to come clean. In the last chapter I had you grab data and assign them to constants, but it wasn't all necessary. You see, every time you execute a macro, you actually already have access to the token and actor selected by the user (you). I just wanted to make sure you were able to find that data by drilling through the `game` and `canvas` objects, which is going to be an important skill from here on out. You'll still want to set some constants though. You might have a way to get the token and the actor, but you'll still probably want a constant for the `SLOT`, `SHEET_ID`, `SPELL_LIST_ID` and the `SPELL_ID`. If you want to be able to do things without having to select the token or actor, you might still want all the constants. How you use constants and how you use macros is entirely up to you, but I tend to err on the side of being able to reuse as much of the code as possible and only having to change a few constants.
</details>

In this chapter we will be exploring more things you can do with macros, and it is very much a case of "use what you want, disregard the rest." You already have your animations set up, and have all the power afforded to you by JavaScript, so the world is your oyster. There really isn't a particular order to this stuff, but for the sake of learning I will be adding things one at a time and building up.

### Empowered Nth Cast

I mentioned a neat concept in a tutorial last chapter, and have decided to start there. A caster has some special ability where every seventh time they cast a certain spell, it surges with greater power. For this example we are going to make the spell be Burning Hands, and the empowered effect will be that the spell is 15 degrees wider, and we will emphasize the awesomeness by ramping up the volume, tintAlpha, and animation speed/intensity. We'll only have a single light and sound listed in our manifest JSON, with the light object looking like this:

```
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

```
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

```
let four = 4;
let two = Math.sqrt(four); // a Square Root function that will take in a value and RETURN its square root
```

That first part though, the stopping execution, is core to a concept called short circuiting. We haven't talked about `else` yet either, but when paired with `if`s it can be used to make super complicated branching logic that covers all sorts of mutually exclusive conditions. Feel free to read up on [else](https://www.w3schools.com/js/js_if_else.asp) and conditionals in general here. You could have a function be nothing but a sea of nested `if`s and `else`s but if you do so it can get really tricky to follow the logic and avoid bugs. Enter short circuiting. Instead of putting too much stock in `else`s, short circuiting is the practice of conditionally `return`ing as soon as you know the function should stop. If we don't have an actor for some reason or if we can't find an important data field on an actor, we don't want to continue with the function or else something will break. So instead we safely halt execution with a `return` statement.

Based on the above, you might have already guessed what `!` does. It returns the `true` if the thing following it is falsy, and returns `false` if the thing following it is truthy. It's often referred to as `not` because... that's what it is. Fun fact: you can do !! and it actually serves a pretty good purpose. While checking truthy/falsy values is fine and all, sometimes you want your code to explicitly return `true` or `false` instead. A `shouldDisplayActor()` function could just return either `null` or the value of one of the actor's special flags, but the function's purpose is to give you `true` or `false` and `!!` makes that a guaranteed outcome.

Finally we have the [ternary](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Conditional_Operator) operator. I've grown to hate it less over the years, but I still think it takes too much getting used to and doesn't read well. Ternary operators are essentially a more powerful shorthand for quick and dirt `if`/`else` statements.
`return isOdd : 1 ? 2` is essentially the same as

```
if(isOdd) {
  return 1;
} else { 
  return 2;
}
```

So it might seem a bit silly and cryptic at first, but the power of it really comes into play when assigning values to different object fields or array elements. Unlike `if`/`else`, ternaries can be effortlessly and seamlessly dropped into an assignment of a variable within an object within an object within an array within an object within an array within an array within an array. You would hope you don't have to do that sort of thing super often, but as it _terns_ out, you will. You don't need to fear the ternary operator, just respect it and get to know it.
</details>

`//TODO: come back an finish this`