# 🚪 5City Doorlocks

![Lua](https://img.shields.io/badge/Lua-2C2D72?style=flat-square&logo=lua&logoColor=white)
![FiveM](https://img.shields.io/badge/FiveM-F40552?style=flat-square&logo=fivem&logoColor=white)
![ESX](https://img.shields.io/badge/framework-ESX-1a1b27?style=flat-square)
![NUI](https://img.shields.io/badge/UI-HTML%20%2F%20CSS%20%2F%20JS-7aa2f7?style=flat-square)

Door lock system for **FiveM** roleplay servers running **ESX**, from the 5City server.
Doors are defined in a single config file, access is limited by job, and a small NUI prompt shows the door state when a player is nearby.

## ✨ Features

- Any number of doors, each with one or more door objects (double doors supported)
- Job-based access — only listed jobs can lock / unlock a door
- Lock / unlock with **E** when standing next to the door
- Per-door interaction distance
- Options for heavy doors, lock-pickable doors and a "locking" state
- Door state synced to every player through the server
- NUI prompt (HTML / CSS / JS) showing whether the door is locked

## 📁 Structure

```
5City-doorlocki/
├── __resource.lua     # resource manifest
├── config.lua         # door definitions
├── client/main.lua    # proximity checks, key handling, NUI messages
├── server/main.lua    # config callback and state sync
└── html/              # NUI prompt (index.html, css, js)
```

## ⚙️ Configuration

Each door is an entry in `Config.Doors` (`config.lua`):

```lua
[1] = {
    ['DoorName']   = 'Police Front Door',
    ['TextCoords'] = vector3(434.81, -981.93, 30.89), -- where the prompt is shown
    ['Autorized']  = { 'police', 'judge' },           -- jobs allowed to use the door
    ['Heavy-Door'] = false,
    ['Locking']    = false,
    ['Locked']     = false,                           -- state after server start
    ['Pickable']   = true,
    ['Distance']   = 2.5,                             -- interaction range
    ['Doors'] = {
        { ['ObjName'] = 'gabz_mrpd_reception_entrancedoor', ['ObjYaw'] = -90.0, ['ObjCoords'] = vector3(434.7, -980.6, 30.8) },
        { ['ObjName'] = 'gabz_mrpd_reception_entrancedoor', ['ObjYaw'] =  90.0, ['ObjCoords'] = vector3(434.7, -983.2, 30.8) },
    },
},
```

## 📦 Installation

1. Copy the folder to your server's `resources` directory (e.g. `resources/[5city]/5City-doorlocki`).
2. Make sure **es_extended** starts before this resource.
3. Add to `server.cfg`:
   ```cfg
   ensure 5City-doorlocki
   ```
4. Edit `config.lua` to match the doors and jobs on your server.

## 🧩 Requirements

- [FiveM](https://fivem.net/) server
- [ESX](https://github.com/esx-framework/esx_core) (`es_extended`)

---

<sub>Part of the 5City script collection by [Patrixon](https://github.com/INFIINITY).</sub>
