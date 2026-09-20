[中文](https://github.com/Log4jErr/CC-IFM/wiki/zh/组网) | [English](https://github.com/Log4jErr/CC-IFM/wiki/en/Networking)

# Networking

This page explains how to set up the hardware environment IFM needs.

## What an IFM network is made of
An IFM network is built on the **wired** network, which consists of:
- Cable (`computercraft:cable`) - plays the role of AE2 cable.
- Wired modem (`computercraft:modem`) - plays the role of AE2's import bus + export bus + storage bus + pattern provider.

### How to connect it
- Unlike AE2, the wired network has no "channels" and IFM has no subnets by design: every block can and should join one and the same wired network.
- Wired modems come in two shapes, the flat one and the full-block one; both work. The flat one only reaches peripherals in one direction, the full-block one reaches all six sides.
- Both wired modems and cable carry the network, so using wired modems instead of cable everywhere is possible, but not recommended.
- The wired network has one other limit: devices whose connecting path is longer than 256 blocks cannot talk to each other.

```
Warning: no path in the wired network may be longer than 256 blocks; peripherals beyond that distance go offline.
```

### Peripherals
A peripheral is one capability of a block that IFM can operate. A block only exposes its peripheral to IFM when it sits next to a wired modem of the IFM network.
One block may have several peripherals - for example the basin from the Create mod has both an item-inventory peripheral and a fluid-storage peripheral at the same time.

IFM supports these generic peripherals:
- Inventory: any block that can store items has it.
- Fluid Storage: any block that can store fluids has it.

It also supports special peripherals for specific blocks:
- Advanced Computer: roughly AE2's ME controller + crafting storage. This peripheral is **required**.
```
Note: a computer cannot extend the wired network by itself - it has to be attached through a wired modem too. It is a terminal device.
Warning: attaching one advanced computer to two wired networks through two wired modems does NOT bridge them; running IFM in that situation has unpredictable consequences. Do not do it.
Warning: a plain Computer (the cheaper iron-ingot version) cannot run the IFM software - IFM is multi-threaded software and a plain computer has no threading.
```
- Redstone Relay: the redstone relay block has this peripheral and can send and receive redstone signals. Roughly AE2's level emitter with a crafting card - and more.
- Crafting Turtle: a crafting turtle that has the IFM software installed and runs IFMCrafter has this peripheral and can craft items. Roughly AE2's molecular assembler, but faster - and it can only do crafting-table recipes.

To attach a peripheral to IFM you put the block next to a wired modem in the network **and right-click the modem so it is enabled**.
A wired modem that is not enabled does not see the peripherals around it.

## Example network
Here is an example of a correct IFM system, containing:
- 13x wired modem (6x flat, 7x full block)
- 8x chest
- 3x advanced computer
- 2x furnace
- 2x barrel
- 1x brewing stand
- 1x mechanical arm (from the Create mod)
- 1x depot (from the Create mod)
- 1x crafting turtle
- 1x dispenser
- 1x waterlogged leaves
- <img width="1159" height="684" alt="image" src="https://github.com/user-attachments/assets/5301f006-86aa-4f26-b07e-843ee935a7f6" />
- As shown, every block is organised onto one network with cable and wired modems.
- Once configured, this example network can do process-driven crafting-table crafting, smelting, brewing and mechanical-arm assembly, and it can extract from and insert into containers.
- The rest of this wiki keeps using this example.

Next: [Installation](https://github.com/Log4jErr/CC-IFM/wiki/en/Installation)
