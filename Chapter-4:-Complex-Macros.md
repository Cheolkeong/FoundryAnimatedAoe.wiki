So you've made all sorts of cones and bursts and emanation spells animations and now it's just muscle memory. You're setting up and reading flags to apply meta magic effects and you've got short circuiting implemented to conditional prevent animations from going off. But you're hungry for more. I can't blame you. In this final (for now) chapter, we are going to walk through the Magic Missile animation from the read me. The good news? All the hard work has already been taken care of.

This spell can target up to 3 different targets within a large range. The range is absurd enough that we probably don't need to mark it, but since we will be creating multiple templates for the first time anyway, let's give it a whirl. Instead of using `canvas.templates.create()`, we use `createMany()`. We talked briefly before about how placeable objects on the canvas is a bit expensive and works asynchronously, so whenever we create or delete multiple lights, templates, sounds, we need to be sure to use `createMany()` or `deleteMany()`.

```js
const templateConfigs = await canvas.templates.createMany([
	{
	  t: "circle",
	  user: game.user._id,
	  x: casterToken.x + 128,
	  y: casterToken.y + 128,
	  direction: 0,
	  angle: 360,
	  distance: 120,
	  borderColor: "#7700ff",
	  fillColor: "#2330e8",
	  texture: ""
	},
	{
	  t: "circle",
	  user: game.user._id,
	  x: casterToken.x - 256,
	  y: casterToken.y,
	  direction: 0,
	  angle: 360,
	  distance: 5,
	  borderColor: "#7700ff",
	  fillColor: "#2330e8",
	  texture: ""
	},
	{
	  t: "circle",
	  user: game.user._id,
	  x: casterToken.x + 512,
	  y: casterToken.y,
	  direction: 0,
	  angle: 360,
	  distance: 5,
	  borderColor: "#7700ff",
	  fillColor: "#2330e8",
	  texture: ""
	},
	{
	  t: "circle",
	  user: game.user._id,
	  x: casterToken.x + 128,
	  y: casterToken.y - 384,
	  direction: 0,
	  angle: 360,
	  distance: 5,
	  borderColor: "#7700ff",
	  fillColor: "#2330e8",
	  texture: ""
	}
]);
const [areaOfEffect, target1, target2, target3] = templateConfigs;
```

The numbers for the target templates were a bit arbitrary, just to give the effect of multiple targeting reticles popping out near the caster token. Now, we are applying these templates for a complex animation, but even simpler burst spells can make good use of having at least two templates: one for the cast range and one for the aoe itself. As usual, make good use of the `ui.notifications` to help teach the player how to use the macro. In this case, we want the player to drag each smaller template to a target. If they want to batter a single enemy with all 3 missiles, hopefully they scatter them ever so slightly for an added visual effect.

In our hook, we are going to make use of a helper I've added to `AnimatedAoe`. As of 10/19/2020, his name is `TrigHelper`, but you can call him `game.animatedAoe.trigHelp`.

```js
let {x, y} = areaOfEffect;
let {x: x1, y: y1} = target1;
let {x: x2, y: y2} = target2;
let {x: x3, y: y3} = target3;
let delta1 = game.animatedAoe.trigHelp.findDistanceDelta(x1 - x, y1 - y) * 5 / 256;
let delta2 = game.animatedAoe.trigHelp.findDistanceDelta(x2 - x, y2 - y) * 5 / 256;
let delta3 = game.animatedAoe.trigHelp.findDistanceDelta(x3 - x, y3 - y) * 5 / 256;
```

Now those 5's and 256's are examples of me being a bad noodle. Here we are trying to get the distance between the center of the caster token and each template. We are converting the distance on the coordinate plane to the grid units used in lighting. We should really be using constants for `GRID_UNITS` and `PIXELS_PER_SQUARE` or something like that, and set them accordingly at the top of the function. Or reference the game's settings to grab that data. Or both! But I didn't here. Now `trigHelper` is about to really help us out. We need to know which direction each light source needs to face and how much of an angle it needs to have in order to be one square wide when it reaches the target square. YIKES! It actually doesn't end up being too bad though. I end up using two light sources for each cone, plus two light sources for each target circle. I use three different pew pew spell sounds, but you can use whatever you want (duh).

```js
const stateAnimation = {
  lights: [
  	{
		x,
		y,
		dim: delta1,
		bright: delta1,
		rotation: game.animatedAoe.trigHelp.findRotation(x, y, x1, y1),
		angle: game.animatedAoe.trigHelp.findAngle(256, x, y, x1, y1)
  	},
  	{
		x,
		y,
		dim: delta2,
		bright: delta2,
		rotation: game.animatedAoe.trigHelp.findRotation(x, y, x2, y2),
		angle: game.animatedAoe.trigHelp.findAngle(256, x, y, x2, y2)
  	},
	{
		x,
		y,
		dim: delta3,
		bright: delta3,
		rotation: game.animatedAoe.trigHelp.findRotation(x, y, x3, y3),
		angle: game.animatedAoe.trigHelp.findAngle(256, x, y, x3, y3)
	},
	{
		x,
		y,
		dim: delta1,
		bright: delta1,
		rotation: game.animatedAoe.trigHelp.findRotation(x, y, x1, y1),
		angle: game.animatedAoe.trigHelp.findAngle(256, x, y, x1, y1)
	},
	{
		x,
		y,
		dim: delta2,
		bright: delta2,
		rotation: game.animatedAoe.trigHelp.findRotation(x, y, x2, y2),
		angle: game.animatedAoe.trigHelp.findAngle(256, x, y, x2, y2)
	},
	{
		x,
		y,
		dim: delta3,
		bright: delta3,
		rotation: game.animatedAoe.trigHelp.findRotation(x, y, x3, y3),
		angle: game.animatedAoe.trigHelp.findAngle(256, x, y, x3, y3)
	},
	{x: x1,	y: y1},
  	{x: x2,	y: y2},
  	{x: x3,	y: y3},
        {x: x1,	y: y1},
  	{x: x2,	y: y2},
  	{x: x3,	y: y3},
  ],
  sounds: [{x, y},{x, y},{x, y}]
};
```

It's that easy! Oh, and you'll want to be sure that when it's all done you use something like this. You do NOT want to delete templates one at a time.

```js
let deletedTemplates = await canvas.templates.deleteMany(templateConfigs.map((template) => {
  return template._id;
}));
```

That's pretty much all I've got for now. I'll probably be adding a bit more to this over the next couple weeks and then dial back my efforts as I shift my focus towards actually getting ready to GM some Pathfinder 2e!

This probably is not the place to do this, but upcoming feature ideas I have are:
- using animationManifest for setting up templates nicely.
- allowing for an option in animation manifest to clone the same base light config multiple times without having to type it multiple times in the JSON. 12 lights in one config object is a bit silly when there were really only 4 distinct light sources.
- more math support and other helpers! Specifically to make animations that aren't cones or circles! Ominous pentagrams, holy sigils, or even... just a straight line.
