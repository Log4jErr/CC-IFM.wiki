[中文](https://github.com/Log4jErr/CC-IFM/wiki/zh/自动合成) | [English](https://github.com/Log4jErr/CC-IFM/wiki/en/Auto-Crafting)

# Auto-crafting

This page is about IFM's auto-crafting.

## How auto-crafting works, briefly
- IFM's auto-crafting works like auto-crafting in other mods (AE2, RS, ID, Create): it is a logistics process.
- Following a pre-defined crafting path it feeds machines from the materials you have and crafts step by step towards the final product.
- In our example the storage holds glass, nether wart, coal, gunpowder and cobblestone, and you can order IFM to craft a Potion of Infestation.

## Defining a process
- A process is the smallest indivisible crafting step. In this example, crafting the Potion of Infestation starts by crafting glass bottles out of glass at a crafting table - that is one indivisible step.
- After installing IFM on a crafting turtle and running IFMCrafter, "Turtle crafter" appears immediately in "Peripherals & Definitions".
- Next, create a process, pick machine type "Turtle crafter" and set the inputs. The input operations should be
  `[input item glass amount 1 slot 1] [input item glass amount 1 slot 3] [input item glass amount 1 slot 6]`,
  and the output operation `[output item glass bottle min 3 max 3]`.
- When the turtle crafter crafts at a crafting table, slots [1,2,3] map to the first row of the crafting grid, [5,6,7] to the second row and [9,10,11] to the third row - so the setting above simply puts the glass into the right grid slots and then extracts the crafted items.
- Once the process exists you can see three nodes in the "Process dependency graph": the glass node points at the process node, which points at the glass-bottle node.
- Start auto-crafting either by clicking the glass-bottle node in the dependency graph, or by Shift+middle-clicking the glass bottle entry on the "Resources" page and entering an amount.
- If everything is right you will see the glass in "Resources" go down and "glass bottle" appear after you start crafting.

## Defining machines
- The turtle crafter is an exception: IFM knows exactly how to use it. For other machines IFM is merely connected to a pile of containers and does not know which of them are your machines. In this potion example the machines involved are a furnace (two identical ones, in fact), a brewing stand and a dispenser + redstone relay - so machines have to be defined before IFM can use them the way it uses the turtle crafter.
- For example, we want the dispenser to fill glass bottles with water to make water bottles; after inserting a glass bottle the dispenser still needs a redstone signal to work once. Here the dispenser plus the redstone relay next to it are effectively a machine that turns a glass bottle into a water bottle. So: create a machine type first, with any name - "dispenser with water", for instance.
- Next you will see an empty "dispenser with water" machine type card under "Peripherals & Definitions". Click its "Add machine" button to create one machine of that type, because a machine type can have several machines (our two furnaces, for example, should become two machines).
- The machine card has three parts: input containers, output containers and redstone signals. Drag the dispenser card into the input containers card, then drag the dispenser card into the output containers card as well (because we insert items into this dispenser and also extract items from it). Drag the redstone relay card into the redstone signals card. The dispenser machine is now set up.
- Then, exactly like with the turtle crafter, create a process that uses the "dispenser with water" machine, with inputs `[input item glass bottle amount 1] [emit redstone pulse redstone signal index 1 all sides]` and the output `[output item water bottle amount 1]`.
- The "Process dependency graph" now shows a complete chain from glass to water bottle: if storage has no glass bottles, crafting a water bottle first crafts glass into glass bottles and then turns them into water bottles.

## Maximum multiplier
- Take the turtle crafter: if you want more than one product you can stack the whole batch of materials into the turtle crafter instead of crafting one at a time.
- The maximum multiplier multiplies the input amounts of the process - and, of course, the expected products as well.
- The "timed wait" time in input operations is multiplied as well, but the "timed wait" in output operations is not. That is deliberate.

## Machine parallelism
- Some machines can serve several processes at the same time - a hopper feeding a composter, for instance, keeps working no matter how many processes use it at once. For those, set the machine parallelism to a value greater than 1.


## Slot matching
- Item inputs and outputs can specify a slot. Suppose you want to use a furnace to craft 8x charcoal out of 1x charcoal + 8x logs (by the way, AE2 cannot do this recipe directly, IFM can): unless you pin the extraction slot to exactly the furnace's output slot, crafting 16x charcoal will extract the one charcoal that was meant to be fuel as if it were a product.
- The filter-based extraction of a machine's output container only takes what matches the configured product.

## Filters
- Sometimes a material or a product of a craft is a whole class of items - crafting planks out of any log, for example.
- You can create a filter whose rules match a class of items; for logs the rule could be the tag `#minecraft:logs`.
- Filters can be referenced by processes.

## Placeholders
- Sometimes you want IFM to trigger something without actually crafting an item - for example sending redstone pulses to a few relays in sequence to play music!
- In that case set the output product to a placeholder.
- "Placeholders" show up in the "Resources" panel; triggering a placeholder craft runs the sequence of input operations.

## Abstract processes
- When creating a process you can start from the settings of an existing process instead of from scratch.
- For input and output item/fluid operations you can set the item/fluid name to `abstract`; the process then becomes an abstract process that exists only to be copied when creating new processes, and cannot be used directly.
- After starting from an abstract process you can clear all `abstract` operations with one click; the process is usable then.
- For example, you may need to create a lot of crafting-table processes: create an abstract process that is
  `[input item abstract amount 1 slot 1] [input item abstract amount 1 slot 2] [input item abstract amount 1 slot 3] [input item abstract amount 1 slot 5] [input item abstract amount 1 slot 6] [input item abstract amount 1 slot 7] [input item abstract amount 1 slot 9] [input item abstract amount 1 slot 10] [input item abstract amount 1 slot 11] -> [output item abstract amount 1]`,
  then start new crafting-table processes from it and replace the `abstract` entries of the slots the recipe needs with the real items.

# Troubleshooting
- Q: The product extracted from my machine is not the item I wanted - it is not filtered by the configured item!
- A: Same cause as on the previous page: make sure the machine's output position is only extracted by IFM and that no other automation (a hopper, for example) can take items out of it. In other words, products in a machine's output container should not disappear by any means other than IFM extracting them.
- Q: My process has "catalysts" (buckets, for instance) that should be recycled, but IFM crafted lots of them instead.
- A: Processes can set a priority for output products; give the invariant items of a recycling process a higher priority so IFM prefers to use them as materials.
