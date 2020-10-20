Now that we are using a bunch of macros and setting and reading flags, I think it is worth mentioning how much of a wonderful addition the [Macro Marker](https://foundryvtt.com/packages/macro-marker/) module is. With Macro Marker you'll get a new tab on the macro overlay where you can write logic for determining whether or not to highlight the icon and give it a border. The only requirement is that your script in the marker needs to return something, and you get the highlighting and border based on whether that return value is truthy or falsy. Moreover, the border color is configurable so you can color code everything! Consider this interlogue over, because the rest of this is just examples of ways you can apply everything you know up to this point. I'm going to use PF2E classes as examples.

All Spellcasters:

- Cantrip: If prepared and token is selected - teal

- Spell: If prepared and token is selected and slots remaining - fuschia

- Focus Spell: If token selected and focus points remaining - yellow

- Metamagic: If token selected - blue

- Cast/Cancel: If casting a spell and token not selected - red

All Martials:

- Weapon Attack: If token selected and weapon equipped - white

Alchemist:

- Various bombs: If in stock with token selected - fuschia

- Poison: If in stock with token selected - lime green - use another flag to denote a poisoned applied to a weapon

- Elixirs: If in stock with token selected - lavender

- Quick Alchemy: If infused reagents remaining - cyan - use a flag like metamagic to prevent the next bomb/poison/elixir from consuming a quantity, decrease a flag corresponding to infused reagents.

Barbarian:

- Rage feats: If raging and token selected - orange - use a flag to track rounds of rage remaining.
Concentration actions: add a check to make sure not raging - whatever the normal color for the macro should be.

Cleric:

- Heal Spell: Normal spell logic and color, but consider using a flag to track how many actions are being spent on the cast. branching logic in the macro can change it from the single target heal to a big area animation.

Swashbuckler:

- Finishers: If selected and panache - purple - use a flag to track panache

Ranger:

- Hunted Prey Feats: If hunted prey active - leaf green