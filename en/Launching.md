[中文](https://github.com/Log4jErr/CC-IFM/wiki/zh/启动) | [English](https://github.com/Log4jErr/CC-IFM/wiki/en/Launching)

# Launching

## Server-side entry points
After the IFM installer has run it creates an `ifm/` directory next to itself with three startable programs:

### IFMMaster.lua
- This is the IFM master program. Exactly one computer in the wired network must run it for IFM to work.
- The computer that starts this program becomes the master of the IFM network.
```
Warning: never let two computers on the same wired network run IFMMaster.
```
- After the master starts it prints its information on the computer terminal, including the room name.
- Note that room name down - you need it later to connect the web terminal.
- The room name is generated randomly the first time IFMMaster starts. You can pass `--room <room>` when starting IFMMaster to use a fixed room name instead. Make sure a room name you choose yourself is complex enough: accidentally connecting to someone else's room can have unpredictable consequences.

### IFMWorker.lua
- This is the IFM worker program; any number of computers in the wired network may run it.
- The computer that starts this program becomes a worker of the IFM network.
- IFMMaster automatically uses the IFMWorkers running on the same network to speed operations up.
- IFM has a load metric: when the number of tasks exceeds the maximum load, it slows down.

### IFMCrafter.lua
- This is the IFM turtle-crafter program; any number of crafting turtles in the wired network may run it.
- The crafting turtle that starts this program becomes a turtle crafter of the IFM network.
- A crafting turtle is a turtle with a crafting table upgrade; this program only works properly on a crafting turtle.
- The turtle crafter is picked up by IFM as a preset machine, used for crafting-table crafting.

## Minimum setup to run
- One advanced computer running IFMMaster anywhere in the wired network is enough for IFM to work.
- IFMWorker raises the number of parallel tasks; the master has 32 parallel slots of its own too, but the "master does tasks itself" switch in the web settings is **off by default** (the master only works on its own while no IFMWorker is online).
- IFMCrafter provides dedicated crafting-table crafting. If you have another way to craft at a crafting table, it is not your only option.

## Starting the server at boot
- If the chunk the computer is in gets unloaded (for example because every nearby player logs off) the program stops running, and it does **not** resume when the chunk is loaded again.
- You can write a startup script that launches IFM when the computer is switched on or when its chunk is loaded.
- Copy the code below into a file named `startup.lua`; the computer runs `startup.lua` once at boot:
- For the IFMMaster:
```
shell.run("fg","ifm/IFMMaster.lua","--room","put your room name here")
```
- For an IFMWorker:
```
shell.run("fg","ifm/IFMWorker.lua")
```
- For an IFMCrafter:
```
shell.run("fg","ifm/IFMCrafter.lua")
```

## Starting the web terminal
- Open this page with your browser to get the web terminal; any internet-connected device works.
```
https://log4jerr.github.io/CC-IFM/frontend
```
- Enter the room name and click connect.
- After that, everything you do with IFM happens in this web terminal.

Next: [Container configuration](https://github.com/Log4jErr/CC-IFM/wiki/en/Container-Configuration)
