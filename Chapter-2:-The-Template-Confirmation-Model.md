My original purpose for developing this module wasn't for fancy animations, but to solve a real TTRPG problem. Not every party member is going to be a rules lawyer with a photographic memory and a knack for quickly setting up / tearing down templates in foundry. Having spell macros from compendiums is great, but I wanted to boost those macros with easy template placement and some other quality of life enhancements. For this chapter, you'll want to have an actor token with a character sheet and spells from a compendium. Thus far I've only done things with Pathfinder 2e, and I can't guarantee some of the specifics will work exactly the same. If experimenting in a test world anyway, you might as well use PF2e as well until you feel comfy figuring things out in another system.

<details>
<summary><b>Using the Developer Tools and Console</b></summary>

If you are pretty new to JS, this chapter might get a little hairy. But just take a deep breath, back up your world, and everything will be fine.

When ready go ahead and drag a spell macro from your character sheet to the macro bar. For my example, I will be using Color Spray. This is going to give us a 1-line script macro with the following: `game.pf2e.rollItemMacro("hdvOUt1mDuJSq7Rm");` Cool! But we need a bit more information before we can get going. Hitting F12 will bring up the console and the developer's tools, which are vital for finding information and figuring out how to do all sorts of things. Hopefully you are using either chrome or foundry's own client. In the console go ahead and type `game` and hit enter. Then do the same for `canvas`. These are two of the most important objects in all of foundry, and they hold a LOT of data about the state of your client. You can expand any node you want to by clicking the caret and you can drill down pretty deep into rabbit holes here. if you'd like to narrow the scope of what you are looking at, simply chain the object into its children. So if you wanted to only see the token layer, you could just type `canvas.tokens` in the console. We want to get some information about the token so lets enter `canvas.tokens.objects.children`. If you have multiple tokens out, the array will have an object for each of them, so just expand them until you find one with a matching name. If `x` is the index of your token in the array, `canvas.tokens.objects.children[x].data.name` should match the token name. We want to get the unique ID for the associated actor, so take a look in `canvas.tokens.objects.children[x].actor.data._id`. It's gonna be another string of garbage characters like the spell macro id above. If you've opened the character sheet during this session, you should also see something in `canvas.tokens.objects.children[x].actor.apps`. It should be something like `<some number>: CRBStyleCharacterActorSheetPF2E`. We're going to want that number. We're almost done here, but go ahead and look in `canvas.tokens.objects.children[x].actor._data.data.items`. Depending on how much you've put on this character sheet, this might be a doozy, but we want to find the `_id` of the list of spells that has Color Spray on the character sheet. For my character it was `r8r76MiHPKivI18L` for prepared occult spells. Once you've finished the scavenger hunt, let's plug those values into your macro.
</details>

```js
// Color Spray Spell Macro

const CASTER_ID = ''; // The actor Id from above

const SLOT = 1; // If for some reason you were rebellious and are working with a different level spell, use that instead 

const SPELL_ID = ''; // Id that came with the spell macro, easy!

const SPELL_LIST_ID = ''; // Id string from the spell list

const CASTER_NAME = ''; // Name of the Token goes between the quotes, e.g. const CASTER_NAME = 'Merlin'
```
<details>
<summary><b>Constants, Comments, Variables, and Naming Conventions</b></summary>

Couple things to note here. Those `//` are the start of `comments` which do not execute as part of the code. You can put `//` at the beginning of a line if you want to temporarily get rid of it, and that's generally better than deleting something you intend to bring back. Next, what we've just done is initialize and assign [variables](https://www.w3schools.com/js/js_variables.asp). In the old days, everything in js was assigned using `var` for variable, but the above values are things we don't want to change so we are declaring them as `constants` using `const.` That's also why we NAMED_THEM_LIKE_THIS. That style of casing, called CONSTANT_CASE, is not required but rather a convention. It reminds you, and anyone else reading your code, that this is a constant value and should not be changed. The entire reason we are doing this is because we *really* do not want to code complex functions that are full of `"r8r76MiHPKivI18L"`, `"LkiuKbVTyxkzXg9l"`, `"7OXDHHdS0e9Vnr3o"`. Your computer can read that stuff just fine but you need to be able to read your code without losing your sanity. Constants are great whenever dealing with "magic numbers" or other just totally arbitrary values like our id strings because if you should ever need to change them, you only need to change them in one place instead of throughout your code. The rest of our code is just going to be referencing `CASTER_NAME` or `SPELL_LIST_ID`. Typically you only use CONSTANT_CASE for simple variables, or an array of simple variables, though I'm sure there are exceptions.

You won't necessarily use CONSTANT_CASE every time you use `const`. It's really just for things that are _hard coded_, which is to say entirely static values that you aren't deriving from anything dynamically. When you use a function to assign a value to a constant, you typically don't use CONSTANT_CASE. The same applies to when you declare functions themselves. In most scenarios, you're going to be using camelCase. Again, nothing will break if you use different casing per se, but being consistent about what casing you use when and why is a good way to avoid silly bugs like trying to invoke `mySUpErCoolFunction` instead of `my_SupErCoolFunction` and everything breaks. For that matter, it's also best to avoid abbreviations, acronyms, initialisms (as a general rule, within reason, and of course with exceptions). You want your code to read like prose and you want to be able to easily find things in it without having to remember what you were thinking three weeks ago when you named a function `gtbnfctl` (getTokenByNameFromCanvasTemplateLayer). You should feel free to use comments to make note of what your code does, but typically people end up changing code without updating comments so the only thing you can count on being up to date is the actual code as written.

I could write about code quality and conventions for a long time, but let's get back to the shiny stuff.
</details>

### Add this to your macro following the constants
```js
const getTokenByName = (tokenName) => {
	return canvas.scene.data.tokens.filter((token) => {
		return token.name === tokenName;
	})[0];
};

const casterToken = getTokenByName(CASTER_NAME);
```
<details>
<summary><b> Arrow Functions, Arrays, Array Methods </b></summary>

The `()=> {}` thing is called an [arrow function](https://www.w3schools.com/js/js_arrow_function.asp) and it's probably a mess to look at right now. There are a couple ways to declare functions in JS and arrow functions are a great shorthand that saves people from writing `function(){}` 5000 times a day during work hours. Next we have `filter`, who is also frequently grouped with `reduce` and `map` in lesson plans. This holy trinity of array methods are really powerful and are a staple when you need to do anything with arrays. I might do an entire side chapter to help explain these beauties, but for now we just need to know this:
- array methods can be called at the end of an array, and can be chained off of each other e.g. `myCoolArray.map(()=>{}).filter(()=>{})`
- functions are variables in JavaScript, and these bad boys take functions as arguments
- [filter()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter) returns a subset of an array. If you are making a soup for your friends, this would be going through the recipe's ingredients and getting rid of everything that someone doesn't like or is allergic to. `['peanuts', 'chicken', 'mushrooms', 'garlic', 'concentrated broth', 'cilantro']` becomes `['chicken', 'mushrooms', 'garlic', ' concentrated broth']`
- [map()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map) returns an array of stuff, the result of performing a function on every element of the array. Since functions have infinite possibilities, maps can handle all sorts of crazy things. In the soup example this could be dicing the chicken, slicing the mushrooms, smashing the garlic, diluting the broth concentrate. In essence `['chicken', 'mushrooms', 'garlic', ' concentrated broth']` becomes `['prepared chicken', 'prepared mushrooms', 'prepared garlic', 'prepared concentrated broth']` because some sort of `prepare` function has been applied to the ingredients.
- [reduce()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/Reduce) takes a function and a potential starting value and collapses the whole array into one single value or object using the function provided. In the soup example, this is turning on a slow cooker and tossing in all the ingredients one at a time. `['prepared chicken', 'prepared mushrooms', 'prepared garlic', 'prepared concentrated broth']` and `slowCooker` becomes `deliciousSoupForEverybody`!
</details>


Next, let's wrap the compendium macro in an anonymous async IIFE and make a few empty lines since the rest of our work is going to be in there. It should look something like this:

```js
// Color Spray Spell Macro

const CASTER_ID = '12bucklemyshoe'; // Don't use these values. Use the ones you found earlier 

const SLOT = 1;

const SPELL_ID = 'hdvOUt1mDuJSq7Rm';

const SPELL_LIST_ID = 'lol8675309';

const CASTER_NAME = 'Merlin';

const getTokenByName = (tokenName) => {
	return canvas.scene.data.tokens.filter((token) => {
		return token.name === tokenName;
	})[0];
};

const casterToken = getTokenByName(CASTER_NAME);

(async () => {
  game.pf2e.rollItemMacro(SPELL_ID);
  // everything else will be going here


})()
```

<details>
<summary><b>IIFE, Anonymous Functions, Asynchronous Functions</b></summary>

An [IIFE](https://flaviocopes.com/javascript-iife/#:~:text=An%20Immediately%2Dinvoked%20Function%20Expression%20(IIFE%20for%20friends)%20is,way%20to%20isolate%20variables%20declarations.) (pronounced "iffy") is an Immediately Invoked Function Expression. Sometimes you want to use a function as soon as you define it, so you wrap the definition with `()` to establish it as an expression and follow it with `()` (along with any arguments in the parentheses) to invoke the function within the expression.

```js
(function callMeRightNow(){
  console.log('OKAY IM CALLING YOU!')
})()
```

You also might notice we didn't bother giving a name to this function. We simply don't need one because this body of code is only ever meant to be run once whenever the macro is clicked. We did the same thing with the function we passed to `filter` above. The filter function is going to do what it needs with each token, but it doesn't really need the ability to call it again later or anything. Since it has no name, this is an _anonymous_ function.

Finally, we have the `async` keyword, standing for [asynchronous](https://javascript.info/async-await). Foundry manages a lot of stuff, and some things take longer than others. The keywords `async` and `await` allow us to better manage our resources, keeping things running while waiting on certain important processes to finish. By declaring a function as `async` we are saying that it will allow us to use the `await` keyword to wait for certain actions to be resolved before moving forward with our code. Any function from the Foundry API that is `async` is likely going to require that we `await` its resolution. Great examples of this can be found in any function that creates or deletes a `MeasuredTemplate`, `AmbientLight`, or `AmbientSound`, which we will be doing a lot!
</details>

Add the following code:
```js
const areaOfEffect = await MeasuredTemplate.create({
  t: "cone",
  user: game.user._id,
  x: casterToken.x,
  y: casterToken.y,
  direction: 45,
  angle: 90,
  distance: 15,
  borderColor: "#09e7eb",
  fillColor: "#c803ff",
  texture: ""
});

const controlName = 'measure';
ui.controls.activeControl = controlName;
const control = ui.controls.controls.find(c => c.name === controlName);
if ( control && control.layer ) {
  canvas.getLayer(control.layer).activate();
}
ui.notifications.info(`Drag the Icon to a corner of your token, then SHIFT + Scroll while hovered to rotate. Click Cancel or Cast when ready`);
```

This creates a template at the caster's coordinates, and switches the user to the measurement view so they can immediately start moving or rotating the template. We've also outputted a handy notification to let the player know how to use this. Only the player will get this notification.

<details>
<summary><b>Await, If, Truthy/Falsy, avoiding bugs</b></summary>

This is a great example of using `await` for an `async` function. We don't want to switch to the control layer until the `MeasuredTemplate` is finished being added to the `Canvas`, and assigning it to a constant gives us a way to use its data later. You might also notice the `if` statement. `if` is a crucial tool for adding [conditional logic](https://www.w3schools.com/js/js_if_else.asp) to your code. If the expression within it evaluates to a "truthy" value, the block of code executes. If it evaluates to a "falsy" value, then the block doesn't execute. Any boolean `true` will be truthy and any boolean `false` will be falsy, but any other type can also evaluate to a [truthy/falsy](https://www.sitepoint.com/javascript-truthy-falsy/) value. `null` or `undefined` objects, for example, are falsy. The `&&` [AND](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Logical_AND) operator checks for both things on either side being truthy, returning the last value if everything is truthy or the first falsy value. The `||` [OR](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Logical_OR) operator checks for at least one truthy value, returning either the first truthy value it finds or returning the last value. This `or` is not exclusive. You might be checking for whether it's dark outside by whether it is `(nightTime || veryStormy)`. If it is night time, it's going to be dark regardless of the weather, and if it is very stormy it's going to be dark regardless of the time of day. If both are true, it's still dark!

In our case, this statement is just checking to make sure that neither `control` nor `control.layer` are `null` before passing `control.layer` into the canvas method.

It is worth noting that when using `if` you can do things a number of ways.

```js
if(true) console.log('Inline if! I got places to be!');
if(true)
  console.log('I like to deep fry frozen turkeys while shirtless! I also spent my entire 401k on lottery tickets!');
if(true) {
  console.log('I like to use my turn signal, and I get my car inspected without waiting for it to expire');
}
```

All are valid, but please get into the habit of always doing the third option. `if` doesn't require `{}` wrapping the code if it is one line, but humans are quite prone to error and there is a solid chance you or someone else will want to update your code to do more when that condition is met. The moment you leave an unwrapped `if` line laying around you are signing yourself over to have a big headache sometime in the future. The more you do it, the more bad stuff will happen. If for whatever reason you MUST do it inline or just feel like it to save space, do yourself a favor and wrap it inline, like this.
`if(true) { console.log('I might be in a hurry, but safety comes first.') }`

</details>

Now we are ready to add a Hook to make this do something.

```js
window.Hooks.once('spellcast', async ({successful}) => {
  // more empty space, we will be adding more to this hook later
  
  let wasDeleted = await areaOfEffect.delete();
});
```

<details>
<summary><b> Let, Once vs On, Namespacing </b></summary>

I don't have much to say about `let` at the moment, but just know that it is [an alternative](https://www.w3schools.com/js/js_let.asp) to `const` when declaring variables. To oversimplify, you want to use `const` when you are making sure the variable cannot be reassigned, and you want to use `let` otherwise. It really didn't make much of a difference which one we used here.

We talked about `Hooks` before. `Hooks.call(nameSpace, optionalArgument1, optionalArgument2)` tells anybody listening for an event on that `nameSpace` to do whatever they need to do, potentially making use of some other arguments passed in. `Hooks.on(nameSpace, function(optionalArgument1, optionalArgument2){})` and `Hooks.once(nameSpace, function(optionalArgument1, optionalArgument2){})` are how you set up listeners to catch the events and handle them. The difference between them is that `Hooks.on` will trigger on every instance of the event, whereas `Hooks.once` happens only the next time the event is triggered. You could think of `Hooks.once` as a single town guard who springs into action whenever the alarm is sounded, only to die valiantly. `Hooks.on` is more like a unit of guards with limitless supply. Every time the alarm is sounded, a guard will go handle it. For most of what we are doing, we will want `Hooks.once`. Otherwise, every time the player clicks the macro we could be doubling the animations or, more likely, running into nasty bugs because the data our hook function relies on no longer exists.

</details>

You should be careful with your namespacing. Our `'spellcast'` namespace is pretty generic, and at risk of colliding with other modules' hooks and such. A safer practice would be to use a namespace like `'myAwesomeStuff.spellcast'` because you know that no other module is going to be listening for something like that or calling something like that. To avoid issues coming from multiple players using these macros, you might consider namespacing things further like `'myAwesomeStuff.merlin.spellcast'`.

Now create two more script macros, `Cast` and `Cancel`:

```js
// Cast Macro
const controlName = 'token';
ui.controls.activeControl = controlName;
const control = ui.controls.controls.find(c => c.name === controlName);
if ( control && control.layer ) canvas.getLayer(control.layer).activate();

Hooks.call('spellcast', {successful: true});
```

```js
// Cancel Macro
const controlName = 'token';
ui.controls.activeControl = controlName;
const control = ui.controls.controls.find(c => c.name === controlName);
if ( control && control.layer ) canvas.getLayer(control.layer).activate();

Hooks.call('spellcast', {successful: false});
```

You'll notice that they are almost exactly the same. They both return us to the `'token'` view on the canvas, and they both call an event. Whether we want to commit to casting the spell or not, we want to delete the template(s) we created with the spell macro. The code for that deletion is already in the macro's hook, so give it a try.

<details>
<summary><b>Boilerplate Code, Refactoring</b></summary>

We just made two macros using the same 4 lines of code, and only one value different in the fifth line. Chunks of code that you find yourself copypastaing to multiple places with pretty much no difference are referred to as [Boilerplate Code](https://en.wikipedia.org/wiki/Boilerplate_code). Sometimes there is nothing wrong with boilerplate code, but programmers by nature tend to prefer automating things that they do all the time. That way, even if you still have to copypasta something, at least it's only a line or two. The act of making significant changes to code without a net change in functionality or behavior is called [Refactoring](https://refactoring.com/). A refactor can be anything from a change in variable names to a systemic overhaul of how everything works under the hood. If `AnimatedAoe` provided a function to handle these first four steps, you could replace all instances of this boilerplate code with something like `game.animatedAoe.viewTokenLayer()` and that would be a solid refactor. As I continue to use this module and develop my own personal macros, I'll likely find the need for functions like this and make them available for users to refactor their code with.
</details>

Now all that you need to do to make this thing complete is call an animation hook when you successfully cast the spell. I'll get it started for you, with 3 light objects because it's Color Spray and it deserves lots of flashing lights. You'll be on your own for setting up your JSON file and adding any sounds. The macro should look something like this.

```js

// Color Spray Spell Macro

const CASTER_ID = '12bucklemyshoe'; // Don't use these values. Use the ones you found earlier 

const SLOT = 1;

const SPELL_ID = 'hdvOUt1mDuJSq7Rm';

const SPELL_LIST_ID = 'lol8675309';

const CASTER_NAME = 'Merlin';

const getTokenByName = (tokenName) => {
	return canvas.scene.data.tokens.filter((token) => {
		return token.name === tokenName;
	})[0];
};

const casterToken = getTokenByName(CASTER_NAME);

const areaOfEffect = await MeasuredTemplate.create({
  t: "cone",
  user: game.user._id,
  x: casterToken.x,
  y: casterToken.y,
  direction: 45,
  angle: 90,
  distance: 15,
  borderColor: "#09e7eb",
  fillColor: "#c803ff",
  texture: ""
});

const controlName = 'measure';
ui.controls.activeControl = controlName;
const control = ui.controls.controls.find(c => c.name === controlName);
if ( control && control.layer ) {
  canvas.getLayer(control.layer).activate();
}
ui.notifications.info(`Drag the Icon to a corner of your token, then SHIFT + Scroll while hovered to rotate. Click Cancel or Cast when ready`);

(async () => {
  game.pf2e.rollItemMacro(SPELL_ID);
  window.Hooks.once('spellcast', async ({successful}) => {
    if(successful) {
      const stateAnimation = {
	lights: [
	{
	  x: areaOfEffect.data.x,
	  y: areaOfEffect.data.y,
	  rotation: (areaOfEffect.data.direction + 270) % 360
	},
	{
	  x: areaOfEffect.data.x,
	  y: areaOfEffect.data.y,
	  rotation: (areaOfEffect.data.direction + 270) % 360
	},
	{
	  x: areaOfEffect.data.x,
	  y: areaOfEffect.data.y,
	  rotation: (areaOfEffect.data.direction + 270) % 360
	}],
	sounds: [{}]
      };
      // Hooks.call() <- review Chapter 1 to figure out what to put here. Hint: it should be three things, and one of them is stateAnimation! 
    }
  
    let wasDeleted = await areaOfEffect.delete();
  });


})()

```

<details>
<summary><b>Review, Destructuring, Modulo, Teaser</b></summary>

You did it! Your first animation! And you did it by using a lot of different things from JS! You used conditionals, asynchronous functions, null checking, events, and constants. The angle should have been set to 90 for three light objects in your config, and that's also where you could have customized their animations, colors, etc to create a unique layered effect. If you enjoy this concept, I would highly recommend finding a module with more sound assets to pull from or purchase a library of sound assets from somewhere like soniss.com. I've been using [this one](https://sonniss.com/sound-effects/sorcery-magic-sound-effects-library/) but it is a bit pricey. In any case, remember that if you are using a server like Forge you'll want to set `"useRootPath": true` on sound objects using assets with url paths, and adjust the path accordingly.

Now before you move on, it's worth taking a moment to consider learning about [destructuring](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment). We used up a lot of lines doing the same thing over and over in my sample light config. Before declaring the `stateAnimation` variable, add the following lines of code:

```js
let {x, y, direction} = areaOfEffect.data;
let rotation = (direction + 270) % 360;
```

This has the effect of reading `areaOfEffect.data` and seeing if it has any values for something called x, y, direction, then assigning any values found to new variables, `x y direction`.

You can now replace the `lights` array with the following:

```js
lights: [{x, y, rotation }, {x, y, rotation }, {x, y, rotation }],
```

I'm literally garbage at counting but I think that ends up saving you 14 lines of code while only introducing 2 lines of code!

By the way, if you were curious about the stuff happening with rotation, remember that in Foundry, the rotation for lights is set to where 0 or 360 degrees is parallel with the y axis, whereas the direction for templates is set to where 0 or 360 is parallel with the x axis. They are always 90 degrees apart if you intend to set them to the same thing. Instead of subtracting 90, we are adding 270 so that the value is always 270 or greater, matching rotation with direction. However, we want to end up with a value between 0 and 360, so we add `% 360` to the expression. The `%` or modulo or modulus or [Remainder](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Remainder) operator returns a remainder after dividing. This is super handy for all sorts of things. Maybe every 7th cast of a spell gets a bigger area with more flashy colors, so you keep track of a `castCount` variable and whenever `castCount >= 7 && castCount % 7 === 0` you:
- add 10 to template.radius, light.bright, light.dim, sound.radius
- set volume to 1 for the normal sound that plays, and set volume to 1 for another sound that's usually silent
- change colors of a few light sources, and potentially increase light.tintAlpha, light.lightAnimation.intensity, light.lightAnimation.speed

But HOW do you do this type of stuff? Well, we set a lot of constants we didn't end up using, and in the next chapter we will be exploring how to do even MORE with our macros.
</details>

There you have it! The Template Confirmation Model for macro animations. You're going to have to drag measurement templates around to determine targeting anyway, but now it is easy to do and provides a ton of flavor!

At this point we still have a serious problem: permissions. Even if you give players permission to mess with templates, they can't actually make new light and sound sources. Behind the scenes, the macro code knows which user is calling it, and it will crash and burn when a user tries to do something it isn't allowed to. In the next Interlogue we will briefly demonstrate how to avoid this issue by using `socket`. The catch is that these macros will only work when a GM user is logged in. It's worth going ahead and making the switch now if you plan on setting up a bunch of player macros, and going forward we will be using `socket` instead of a raw `Hooks.call` when triggering animations. But if you are fine making GM only macros for now and don't want to deal with potentially having two separate machines logged into your server and developing a split personality, feel free to continue making animation hook calls directly.

In our next chapter, we will dive into flags and explore ways of making macros that are functional AND pretty. We will be making use of the other constants we set at the beginning of this chapter, and learn how to account for spell slots, meta magic, and other resources.
