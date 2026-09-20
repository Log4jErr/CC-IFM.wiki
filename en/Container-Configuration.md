[中文](https://github.com/Log4jErr/CC-IFM/wiki/zh/容器配置与大箱子) | [English](https://github.com/Log4jErr/CC-IFM/wiki/en/Container-Configuration)

# Container configuration and the big chest

1. This page explains how to configure containers after you have opened the web terminal and connected to your room.

## Language switch
- The web terminal is localised in Chinese and English for now; click the language button in the top right corner to switch.

## Setting up storage containers
- Right now the "Resources" panel should be completely empty. Even though IFM is connected to a pile of chests, it does not know what they are for yet - you have to give these containers a role.
- To IFM itself, chests, barrels, furnaces, dispensers and that depot from another mod are all just item containers; what they actually do is decided by you.
- Look at the "Peripherals & Definitions" panel: you should see blocks such as "chest" and "barrel" there, and inside each block card there is a peripheral card labelled "item container".
- To make these chests storage containers, drag the chest peripheral card into the "Storage containers" card.
- There are a lot of chests! Dragging them one by one is slow, so you can right-drag to box-select and drag them all at once; holding Ctrl while clicking adds/removes entries from the selection.

## Browsing resources
- Once the chests are storage containers, the "Resources" panel lists the contents and amounts of every chest, as if they were all one big chest.
- You can also change the sort order there, or search by item name / mod name / tag.
- It is not limited to items either: fluid containers can be storage containers as well.

## Setting up output containers
- Now you hit a problem: you see an item in "Resources" and you want to take it out.
- You need a container set up as an "output container" - the one and only barrel in our example is a good candidate (you could also pick a chest, a dispenser or the depot next to it; anything goes).
- As before, drag a peripheral card into the "Output containers" card and it becomes an output container.
- An output-container card can be clicked to give it a more readable name; following our example, call it "output barrel".
- Next, in "Resources", left-click an item to add one, Shift+left-click to add 64, ... The items you picked are listed in the "Pending" panel below; click "Send" and IFM moves them into the output container.
- You can have several output containers and choose which one to send with.
- The same works for fluids.

## Putting items in
- Another problem: you want to put items into IFM's storage. Obviously you can just drop them into any storage container... but sometimes you would have to hunt for a free slot in container after container, which is annoying.
- Better: set a container up as an "input container" - whatever is in it is then moved into storage automatically. That is all there is to it.
- The same works for fluids.

## Storage compaction
- Sooner or later you mix storage containers: in many modpacks you use drawers (one item type each, but lots of it) together with chests (many item types, but less of each).
- Just make all of them storage containers for IFM. IFM treats them the same and starts compacting automatically when free slots run low.
- Compaction matters because, for example, a small amount of an item in a drawer while a large amount of the same item sits in a chest wastes a lot of space - or because items are scattered across many chests. IFM moves them to a better place for you, which beats tidying up by hand.
- You can configure the free-slot percentage that triggers compaction. It defaults to compacting when less than 30% of slots are free; set it to 0 to disable automatic compaction, or to 1 (100%) to always compact.

## Workload
- By now the load shown on the IFM web page should no longer be 0 (you need at least one IFMWorker for load information to show up), because IFM scans container contents regularly and moving items and fluids creates pressure too.
- One scan of one container adds 1 to the load.
- One move of one item stack adds 1 to the load.
- Storage compaction can produce a lot of item moves at once.

## Troubleshooting
- Q: "Resources" shows that I have many items, but the chests actually hold far fewer!
- A: If you connected one container to the network with two wired modems and then set both of its peripheral cards as storage containers, the contents of that container are counted twice. Also, a big chest occupies two blocks - only one of them needs to be attached to a wired modem.
- Q: The "Send" feature sent the wrong items - those are not what I asked for!
- A: Storage containers attached to IFM should not be filled or emptied by anything outside IFM (hoppers, for example), because that creates race conditions. One possible case: IFM believes the container holds item A -> a hopper pulls item A out -> another hopper inserts item B -> IFM tries to pull item A from that slot but actually gets item B. To get rid of this rare event, do not let other automation insert into or take from storage containers at the same time.
- Q: Items listed in "Resources" have no icon and their names are not in my language.
- A: Item and fluid icons come from outside sources, so missing icons for obscure items cannot be fixed (do not worry - every vanilla Minecraft item and the items of a few well-known modpacks are definitely there). You can enable the translate button in the top right corner to machine-translate the names.

Next: [Auto-crafting](https://github.com/Log4jErr/CC-IFM/wiki/en/Auto-Crafting)
