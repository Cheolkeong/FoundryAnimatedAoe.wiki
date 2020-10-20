## New to JavaScript? No problem!

I'm here to help you learn enough to become dangerous. As you follow the wiki, I encourage you to expand and digest the collapsed sections like the one below.

<details>
<summary><b>Documentation links and the importance of a good text editor</b></summary>

Before we get started, please make sure you grab a solid editor like [Sublime Text](https://www.sublimetext.com/). It's free and it will make your life a lot easier. Whether it's writing macros or editing the JSON in your Journal Entry, you want to be able to read your code, and the tabbing, autocompletion, and syntax highlighting included with Sublime should help you do all of this with as few hiccups as possible along the way. Writing code can seem daunting, but just know that even seasoned developers google absolutely everything! There's a wealth of information available at [w3 schools](https://www.w3schools.com/) and [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript), again, totally for free. At different points in this wiki I'll be sure to provide links for further reading on various topics.

(Also, to use more light Animations, be sure to use v0.7.4 or later of Foundry. If you are on an older version, available lightAnimation types include `chroma` and `pulse`)
</details>

### Let's start by saving two new files, `MyFirstMacro.js` and `MyAnimationConfig.json`.

The first thing we are going to mess with is `MyAnimationConfig.json`.

```json
{
   "Drums":{
      "lights":[
         {
            "t":"l",
            "x":"500",
            "y":"500",
            "rotation":360,
            "dim":15,
            "bright":15,
            "angle":"360",
            "tintColor":"#016ba5",
            "tintAlpha":0.65,
            "lightAnimation":{
               "type":"wave",
               "speed":10,
               "intensity":10
            }
         }
      ],
      "sounds":[
         {
            "type":"l",
            "x":"500",
            "y":"500",
            "radius":60,
            "volume":0.5,
            "path":"sounds/drums.wav"
         }
      ],
      "totalDuration":5000
   }
}
```

<details>
<summary><b>Light Config, Sound Config, and the XY Axis</b></summary>

You'll notice this has pretty much everything we need to create an [AmbientSound](https://foundryvtt.com/api/AmbientSound.html) and an [AmbientLight](https://foundryvtt.com/api/AmbientLight.html). The `t` stands for type, and refers to local or global sound/illumination. You'll pretty much only ever want to be making local sounds and lights, so set that to `'l'`. `x` and `y` are, of course, x and y coordinates on the Canvas, but it is worth knowing that in Foundry (and pretty much the entire internet) the y-axis is inverted. (5, 10) is above (5, 15), and (0, 0) is the top left corner of the canvas so you'll practically never need to deal with negative coordinates. Light has a rotation in degrees from 0 to 360, with 0 and 360 directly parallel to the y axis (so facing the bottom of the canvas). the dim and bright fields are 1:1 with what you see in the light creation form, and are measured in grid units, not the actual pixel measurements that determine your coordinates. Radius works similarly.

</details>

You can set `path` within your sound to be whatever sound you'd like, but if using a server, be sure to include the root of your path (i.e. `https://website.com/path/to/my/root/`) as having urls in your journal breaks everything. You'll also want to add `"useRootPath": true"` to your sound object.

<details>
<summary><b>Objects and Arrays: the building blocks of Data Structures</b></summary>

Let's take a moment to look at the difference between `{}` and `[]`. These different brackets and braces denote [Objects](https://www.w3schools.com/js/js_object_definition.asp) and [Arrays](https://www.w3schools.com/js/js_arrays.asp). An object is a single variable that holds potentially multiple variables with names. You could have a `diceObj` object that looks like `{sides: 4, color:'blue'}`. You could find the sides by looking at `diceObj.sides` or the color by looking at `diceObj.color`. Arrays are also single variables that can potentially hold multiple values in a given order. A `diceArr` array might look like `[1, 2, 3, 4]`. You can retrieve various values in the array by passing in an index, with the first item being at index 0. `diceArr[0]` would give us 1, `diceArr[1]` would give us 2, etc. But often when doing things in JavaScript you deal with objects inside arrays and arrays inside objects. For instance, a solid way to keep track of dice in JSON might be something like
```json
{
   "d4":{
      "color":"blue",
      "sides":[1, 2, 3, 4]
   },
   "d6":{
      "color":"red",
      "sides":[1, 2, 3, 4, 5, 6]
   }
}
```
</details>

By using an array of `lights` and `sounds` we are leaving ourselves room to add more lights and sounds for a given animation, but let's stick with one each for now.

Let's move on to that `MyFirstMacro.js`

```js
Hooks.call('animateAoe', 'Drums', {
lights: [{}],
sounds: [{}]
});
```

<details>
<summary><b>Functions, Hooks, Strings, Events</b></summary>

Short and sweet, right? You've probably noticed a new type of brace, the `()`. [Functions](https://www.w3schools.com/js/js_function_definition.asp) are a special type of object that can make things happen when invoked. Whenever you see a function with `()` immediately after it, that's a function being called, or <b>invoked</b>. This particular `Hooks` object and its `call` function are already provided for us by Foundry so we don't have to worry about defining them. We will be getting more into Hooks later, but it's essentially an object that handles various events and different things can listen for these events to trigger other function calls. Within the parentheses are the function's arguments. The first, `'animateAoe'` is a [String](https://www.w3schools.com/js/js_strings.asp) noting the name of the event. The AnimateAoe module *listens* for any `'animateAoe'` event and does stuff whenever such an event occurs. The next two arguments are bits of data passed along with the event, and are made available to AnimatedAoe when it does stuff. `'Drums'` is another string which AnimateAoe uses to look up info in the manifest with. You might even call it a `manifestKey`. the object following it is something we will get into later, but for now just know that it tells AnimateAoe to look in the manifest for one light and one sound under the `'Drums'` entry.
</details>

With those two files, we are almost ready to go. Open the Journals tab and make a journal entry under the Animate Aoe folder. In the editor, click the `<>` to view it in source code form. The journal compiles to [HTML](https://www.w3schools.com/html/default.asp), but you don't really need to learn anything about HTML to deal with this. Clear out anything that might be in there and copypasta the following:

```html
<p><code>

</code></p>
```

Before hitting save, copypasta your entire `MyAnimationConfig.json` file contents into that beautiful empty line. The text in the journal overlay `should look all codey and stuff like this` and then you should be good to go with closing the overlay. Next, go ahead and copy the contents of `MyFirstMacro.js` and open a new macro. You'll want to make sure the `type` is set to `script` with the dropdown. Then paste that bad boy in there and pan to a camera view with (500, 500) in view, i.e. the top left area of your map. For best results, drop a token in the area and have it selected. Be sure you are logged in as a user with GM permissions (our current setup requires this but we will talk through player macros in a later chapter). Now click the macro you just created. You should see pulsing waves of blue light and hear the sound of a loud drum beat for about five seconds, as we set `timerDuration` to 5000 milliseconds.

Next, create another file, `MySecondMacro.js` with the following, and put it in another `script` macro:
```js
Hooks.call('animateAoe', 'Drums', {
lights: [{
	x: 1500,
	tintColor: '#FF5733'
}],
sounds: [{}]
});
```
With your token selected, feel free to give them both a click. You now have a drum battle of red vs blue! The `x` and `tintColor` we set on this macro override the base settings we established in our JSON. In fact, we could have overridden every value set in the JSON if we wanted to. This is helpful for when a player has a metamagic feat that widens the radius of a spell, or if when the evil villain casts a healing spell you want it to be a spooky sound with shadowy purple rather than soothing green. The sky's really the limit, not just because you can adjust these settings on the fly, but also because there's no reason a macro should have to do only one thing. Let's make another file and macro, `MyThirdAndFourthMacro.js`, with the following and put it in a third macro. Don't forget to set the type to `script`!
```js
Hooks.call('animateAoe', 'Drums', {
lights: [{
	y: 1500,
	tintColor: '#FFFF33'
}],
sounds: [{}]
});
Hooks.call('animateAoe', 'Drums', {
lights: [{
	x: 1500,
	y: 1500,
	tintColor: '#36FF33'
}],
sounds: [{}]
});
```

Click all the macros once and enjoy! At this point, we might be mesmerized by the colorful waves but the sound is getting a bit annoying. Go ahead and open `MyAnimationConfig.json` and change the value for `timerDuration` from `5000` to `10000` and the volume from `0.5` to `0.3`. Copypasta that whole thing into the middle of that journal entry like before (replacing the original JSON object) and save it. Click all of the macros again and you'll see they all have adjusted volumes and durations accordingly. This is why we bother with a manifest. Our macros will eventually be doing all sorts of stuff in addition to animations, so we are better off reusing as much of the animation manifest as possible and overriding it only with what we need to for a given character / scenario. Feel free to tinker around with your new macros and the config JSON.

<details>
<summary><b>Getting Hex Color Codes, JS vs JSON, '' vs ""</b></summary>

Color can be represented a number of different ways, but the way Foundry prefers to handle it in these settings is a Hexcode. This string starts with a `#` and has six _hexadecimal_ digits. You are familiar with decimal digits, 0-9, and have probably heard of binary digits, 0-1. _Hexadecimal_ is a number system where the base is 16, so after 9 you have A, B, C, D, E, F for 10, 11, 12, 13, 14, 15. The syntax of a hex code is really just a 2 digit value for Red, 2 digit value for Green, and 2 digit value for Blue, where the values range from 0 to 255. This is why `'#FF00FF'` gives us a really bright purple. [You can use a [color picker](https://htmlcolorcodes.com/color-picker/) to find valid hex codes to plug in as strings for tintColor. Remember, the macros use *JavaScript*, so your strings can use `''` single quotes and your variable names don't need any quotes around them. However, in JSON, all keys (variable names) need to be wrapped in `""` double quotes and strings should be as well. Double quotes work in JavaScript as well, but it is typically convention to use single quotes in js and you'll be seeing that throughout these tutorials.
</details>

If you feel particularly brave, add another object to the `lights` array in the manifest (and in the macros accordingly). Pick a different light animation and play around with layering lights to produce all sorts of cool effects. Once you get comfy doing that, come along to the next chapter where we will be making our macros more dynamic!