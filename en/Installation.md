[中文](https://github.com/Log4jErr/CC-IFM/wiki/zh/安装) | [English](https://github.com/Log4jErr/CC-IFM/wiki/en/Installation)

# Installation

This page explains how to install the IFM software on your hardware.

## Installing from the internet
- If your in-game computer can reach GitHub (usually it can, unless the server admin's region is restricted), you can install IFM with `wget`. Copy this command and run it on your computer:
```
wget run https://raw.githubusercontent.com/Log4jErr/CC-IFM/main/backend/ifm_bundle.lua
```
- The IFM program is fairly big, so make sure the computer has enough disk space. A freshly crafted computer always has enough room for an IFM install.
- If the install prints a Timed Out error, GitHub is unreachable - use the manual install instead.

## Manual install
- First download `ifm_bundle.lua`; in this repository it lives at `backend/ifm_bundle.lua`.
- Then open the computer's terminal: you can upload the file into the computer by dragging it from your OS file manager into the Minecraft client.
- Once it is uploaded, run:
```
ifm_bundle
```
- That is it. The `ifm_bundle` installer deletes itself after a successful install.

## Updating
- When a new IFM version is out, just run the install again to update.

## Installing over the wired network (optional, advanced)
- If you have a pile of computers to install IFM on and cannot reach GitHub, you can use the `netsync` and `netserver` programs in `backend/tools/` of this repository to sync the files over the network between computers.
- `netserver` and `netsync` need the same `name` at startup; a `netserver` pushes files to every `netsync` with the same name.
- Two config files next to the `netserver` script decide what is synced: `syncinclude.txt` lists the paths to include, one per line, files or directories (a directory ends with `/`); `syncignore.txt` lists the paths to ignore, also one per line.
- `netserver` recreates the same directory tree on the client.
- `netsync` only downloads when the server has a newer version; otherwise it keeps waiting.
- `netserver` hashes every file inside the sync scope at startup and only syncs when a hash changed.
- To auto-update IFM with this: install `netserver` on the master node, set the sync directory to `/ifm/` and the ignore directory to `/ifm/data/`; install `netsync` on the worker nodes and run it there. Whenever IFM updates: install the new version on the master first, then restart `netserver` on the master. You probably also want `netsync` to start at boot on the workers (with `shell.run` and `bg` or `fg` you can run several scripts at once, e.g. IFMWorker and netsync).

## Example
- In the example from the previous page there are three advanced computers: switch each of them on and run the command from "Installing from the internet". That is the whole installation.

Next: [Launching](https://github.com/Log4jErr/CC-IFM/wiki/en/Launching)
