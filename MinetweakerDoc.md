<h2>AM2PG tweaks documentation</h2>

<details>
<summary><h3>Custom PowerTypes</h3></summary>

Add/Remove PowerTypes. Can remove 'vanilla AM2' and 'added by AM2PG' recipes, except PowerTypes.NONE with ID 0.
Removing AM2 PowerTypes or AM2PG PowerTypes will 110% result in crash, due to hardcoded references!
* `mods.am2pg.PowerTypes.add(int id, String name, String chatColor)`
* `mods.am2pg.PowerTypes.remove(int id)`

Where:
* powerID is integer id of new PowerTypes. Should be power of 2 (1,2,4,8,16...etc), and new PowerTypes shouldn't exist before;
* name is String representation for that PowerTypes. Will be used as localization key in form of "am2.powerType.X" where x is specified name;
* chatColor is String representation of chat formatting code for color of PowerTypes. Can combine multiple, but result will be same as in Minecraft chat.

Examples:
```
// add new PowerTypes Rose with ID=32 and pink color (§d); Still need to be localized properly
mods.am2pg.PowerTypes.add(32, "Rose", "§d");

// remove PowerTypes Rose with ID=32
mods.am2pg.PowerTypes.remove(32);
```

Consider that after adding new PowerTypes, you still need to manually localize them by creating .lang file and doing something like:
```
am2.powerType.Rose=Rose
```

</details>

<details>
<summary><h3>Essence Refiner recipes</h3></summary>

Add/Remove Essence Refiner recipe. Can remove 'vanilla AM2' and 'added by AM2PG' recipes.
* `mods.am2pg.EssenceRefiner.add(IIngredient output, IIngredient input1, IIngredient input2, IIngredient input3, IIngredient input4, IIngredient input5)`
* `mods.am2pg.EssenceRefiner.remove(IIngredient output)`

Where:
* output is ItemStack that will be crafted. Essence Refiner GUI representation, assume this as [o];
* input1 - input5 is ItemStacks that will be spent. See Essence Refiner GUI representation, assume this as [i1]-[i5].
```
Essence Refiner GUI representation:
    [i1]
[i2][i3][i4] -> [o]
    [i5]
```
Examples:
```
// add recipe that will craft Stick...
mods.am2pg.EssenceRefiner.add(<minecraft:stick>, // o - output stack
  <minecraft:rotten_flesh>, // i1 - top stack
  <minecraft:rotten_flesh>, // i2 - left stack
  <minecraft:rotten_flesh>, // i3 - core stack
  <minecraft:rotten_flesh>, // i4 - right stack
  <minecraft:rotten_flesh>  // i5 - bottom stack
);

// remove recipe for Stick
mods.am2pg.EssenceRefiner.remove(<minecraft:stick>)
```

</details>

<details>
<summary><h3>(Silver) Spell Unlocker recipes</h3></summary>

Add/Remove Spell Unlocker recipes, similar to how Silver Spells is unlocked. Can remove only 'added by AM2PG' unlocks.
* `mods.am2pg.SpellUnlocker.add(String spellPartToUnlock, String... spellParts)`
* `mods.am2pg.SpellUnlocker.remove(String spellPartToUnlock)`

Where:
* spellPartToUnlock is String name ID for spell part. Compendium Doc files usually provides some insight for spell nameIDs, as they refer by it as `<? id="X">` where X is valid spellPartToUnlock.
* spellParts is multiple String name ID's for spell parts.

Examples:
```
// add new Spell Unlock recipe - Will unlock [Nether Feather] spell part if casted spell contains [Self] and (Summon) spell parts in a single spell stage
mods.am2pg.SpellUnlocker.add("NetherFeather",
  "Self",
  "Summon"
 );

// remove Spell Unlock recipe for [Nether Feather]
mods.am2pg.SpellUnlocker.remove(String spellPartToUnlock);
```

</details>

<details>
<summary><h3>Special Summon rules</h3></summary>

Add/Remove Special Summon rule. Can remove only 'added by AM2PG' rules.
* `mods.am2pg.SpecialSummons.add(String from, String to, String... spellParts)`
* `mods.am2pg.SpecialSummons.remove(String from, String to)`

Where:
* from is String representation of creature that spell intended to spawn. Can be either EntityName that used in /summon command, or full class path + class name See examples;
* to is String representation of creature that spell will spawn instead. Can be either EntityName that used in /summon command, or full class path + class name See examples;
* spellParts is multiple String name ID's for spell parts.
* Examples:
```
// add new Special Summon that will spawn Witchery Owl instead of Minecraft Skeleton, if spell contains both (Heal) and (Haste) component in a same stage.
mods.am2pg.SpecialSummons.add("Skeleton", "witchery.owl", "Heal", "Haste");

// all of these also valid
mods.am2pg.SpecialSummons.add("Skeleton", "com.emoniph.witchery.entity.EntityOwl", "Heal", "Haste");
mods.am2pg.SpecialSummons.add("net.minecraft.entity.monster.EntitySkeleton", "witchery.owl", "Heal", "Haste");
mods.am2pg.SpecialSummons.add("net.minecraft.entity.monster.EntitySkeleton", "com.emoniph.witchery.entity.EntityOwl", "Heal", "Haste");

// remove SpecialSummons Rose with ID=32
mods.am2pg.SpecialSummons.remove("Skeleton", "com.emoniph.witchery.entity.EntityOwl", "Heal");
```

Consider not using class argument (`"net.minecraft.entity.monster.EntitySkeleton"`) in favor of EntityName (`"Skeleton"`).
If you don't know EntityName, you can use /mt entities chat command to generate minetweaker.log, and puck up any suitable CLASS argument (first).
You can pick EntityName (second), but it will not be full, and you need to add modid String first.
That's what I got for Witchery Owl:
`com.emoniph.witchery.entity.EntityOwl -- owl`
Then try to add it to script.zs as shown in example, then enter world or reload minetweaker (/mt reload).
minetweaker.log will print something like
`INFO: Adding Summon special transform from [Skeleton] to [witchery.owl]`,
if adding was successful.
And now you know valid EntityName - `witchery.owl`!
There are plenty of simpler ways to get EntityName, but I won't explain it here.

</details>

<details>
<summary><h3>Etherium Extractor & Obelisk fuels</h3></summary>

Add/Remove Obelisk and Etherium Extractor Fuel. Can remove 'vanilla AM2' and 'added by AM2PG' fuels.
* `mods.am2pg.EtheriumFuel.addObeliskFuel(IIngredient fuel, int burnTicks)`
* `mods.am2pg.EtheriumFuel.removeObeliskFuel(IIngredient fuel)`

Where:
* fuel is ItemStack that will be burnt;
* burnTicks is integer measure of time in ticks that Obelisk/Etherium Extractor will generate power.

Examples:
```
// will consume 1 Rotten Flesh to generate power for 100 ticks
mods.am2pg.EtheriumFuel.addObeliskFuel(<minecraft:rotten_flesh>, 100);

// will remove Rotten Flesh from fuels, so it will not generate any power, making fuel invalid. No need to specify quantity
mods.am2pg.EtheriumFuel.removeObeliskFuel(<minecraft:rotten_flesh>);
```

Add/Remove Extractor Fluid fuel. Can remove 'added by AM2PG' fluid fuels.
* `mods.am2pg.EtheriumFuel.addExtractorFluidFuel(IIngredient fuel, int burnTime)`
* `mods.am2pg.EtheriumFuel.removeExtractorFluidFuel(IIngredient fuel)`

Where:
* fuel is FluidStack that will be burnt, measured in milliBuckets;
* burnTicks is integer measure of time in ticks that Etherium Extractor will generate power.

Examples:
```
// will consume 10mB of Lava for 1 tick of generation
mods.am2pg.EtheriumFuel.addExtractorFluidFuel(<liquid:lava> * 10, 1);

// will remove recipe that uses Lava as fuel. No need to specify quantity
mods.am2pg.EtheriumFuel.removeExtractorFluidFuel(<liquid:lava>);
```

Add/Remove Extractor Special fuel rules isn't supported due to lack of Minetweaker3/CraftTweaker 1.7.10 docs (I can't figure out shit!).
So you can't remove Crystal Phylactery special fuel.

</details>

<details>
<summary><h3>Etherium Oscillator basic & special convertation rules</h3></summary>

Add/Remove basic Etherium Oscillator rule. Can remove 'added by AM2PG' rules.
* `mods.am2pg.EtheriumOscillator.addRule(int powerID, float amount)`
* `mods.am2pg.EtheriumOscillator.removeRule(int powerID)`

Where:
* powerID is integer id of PowerTypes that will be transformed by this rule to every other types, that has basic rule. Should be power of 2 (1,2,4,8,16...etc), and PowerTypes should exist;
* amount is float measure of power equivalent to converting 1.0f of specified Etherium Power Type to NONE.

Examples:
```
// PowerTypes COSMIC (AM2PG default PowerTypes for ID 8) will generate 12.0 power equivalents of PowerTypes NONE.
mods.am2pg.EtheriumOscillator.addRule(8, 12.0f);

// remove basic rule for PowerTypes COSMIC (AM2PG default PowerTypes for ID 8). It still can have Special rules to be converted into other types.
mods.am2pg.EtheriumOscillator.removeRule(8);
```

Add/Remove Special Etherium Oscillator rule. Can remove 'added by AM2PG' rules.
* `mods.am2pg.EtheriumOscillator.addSpecialRule(int powerID, ISpecialEtheriumConvertorMineTwearker rule)`
* `mods.am2pg.EtheriumOscillator.removeSpecialRule(int powerID)`

Where:

* powerFromID is integer id of PowerTypes that be transformed from/to by rule. Should be power of 2 (1,2,4,8,16...etc), and PowerTypes should exist;
* rule is function with parameters (int powerToID, float amount, boolean inverted) and return type float:
    * powerToID is integer id of PowerTypes that be transformed to/from by rule. Should be power of 2 (1,2,4,8,16...etc), and PowerTypes should exist;
    * amount is float measure of power inputed in rule function for modification. You may multiply function result by it if you want to create correct rule;
    * inverted is boolean flag, transforming [powerFromID] -> [powerToID] when false and [powerToID] -> [powerFromID] when true. Etherium Oscillator will ALWAYS try to invert rules, setting this flag to true, if it can't find any straightforward rule. This way, you don’t need to register multiple separate rules; a single one is sufficient.
    * returns float measure of power that will be generated when 'amount' is spent. Will not generate if 0.0f, allowing to restrict specified conversions.
Examples:

```
// Remove Special Rule for PowerTypes COSMIC (AM2PG default PowerTypes for ID 8, and for default AM2PG there IS special rule for that)
mods.am2pg.EtheriumOscillator.removeSpecialRule(8);

// Add Special Rule for PowerTypes COSMIC (AM2PG default PowerTypes for ID 8)
// so it will generate 10.0 of ANY power type for every 1.0 COSMIC inputed;
// and 0.05 of Cosmic will be generated per 1.0 of ANY power type inputed.
// If input or output type is PowerTypes ASCENDED (AM2PG default PowerTypes for ID 16), nothing will be generated or spent,
// if there are no other applicable rules for this conversion (in default AM2PG there IS)
mods.am2pg.EtheriumOscillator.addSpecialRule(
    8,
    function(type, amount, inverted)  {
        if(type == 16) {
    		return 0.0f;
    	}
        return inverted ? 0.05f * amount : 10.0f * amount;
    }
);
```

</details>

<details>
<summary><h3>Etherium Condenser recipes</h3></summary>

Add/Remove Etherium Condenser recipe. Can remove 'added by AM2PG' recipes.
* `mods.am2pg.EtheriumCondenser.addRecipe(IIngredient from, IIngredient to, int powerID)`
* `mods.am2pg.EtheriumCondenser.removeRecipe(IIngredient from)`

Where:
* from is FluidStack that will be spent;
* to is FluidStack that will be generated;
* powerID is integer id of PowerTypes that be spent for machine to operate. Should be power of 2 (1,2,4,8,16...etc), and PowerTypes should exist;

Examples:
```
// will consume 7mB of Lava to generate 3mB of Liquid Etherium if there is enough PowerTypes DARK (AM2 default PowerTypes for ID 4)
mods.am2pg.EtheriumCondenser.addRecipe(<liquid:lava> * 7, <liquid:liquidessence> * 3, 4);

// will remove Lava recipe. No need to specify quantity
mods.am2pg.EtheriumCondenser.removeRecipe(<liquid:lava>);
```

</details>