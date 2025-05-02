# Installing the mod

## Mod Manager (Recommended)

![image](https://github.com/user-attachments/assets/d08eb70e-05ad-45e9-9e2a-2b80e5c8d4cf)  
You can install Nebula from [Thunderstore](https://dsp.thunderstore.io/package/nebula/NebulaMultiplayerMod/) using a mod manager such as [R2ModMan](https://dsp.thunderstore.io/package/ebkr/r2modman/) , [Thunderstore Mod Manager](https://www.overwolf.com/app/Thunderstore-Thunderstore_Mod_Manager) or [Gale Mod Manager](https://thunderstore.io/c/dyson-sphere-program/p/Kesomannen/GaleModManager/).  

See [DSP-Wiki](https://dsp-wiki.com/Modding:Getting_Started#Using_the_Mod_Manager) for more specific instructions on how to use it.

## Manual Installation

1. Install [BepInEx](https://dsp.thunderstore.io/package/xiaoye97/BepInEx/) to the Dyson Sphere Program Steam installation folder.
   - Click "Manual Download" on the page linked above
   - Unzip the contents of the zip to `C:\Program Files (x86)\Steam\steamapps\common\Dyson Sphere Program\` (or wherever you have installed Dyson Sphere Program to), `winhttp.dll` and the rest of the zip contents should be next to `DSPGAME.exe`
   - Run the game once to activate BepInEx (new subfolders should appears in the BepInEx folder)
2. Download the latest version of [NebulaMultiplayerModApi](https://thunderstore.io/c/dyson-sphere-program/p/nebula/NebulaMultiplayerModApi/).  
3. Download the latest version of [NebulaMultiplayerMod](https://github.com/NebulaModTeam/nebula/releases/latest) that you want to use. For example: `Nebula_vX.X.X.X.zip`
4. Unzip the contents of the zip files into the `Dyson Sphere Program/BepInEx/plugins` folder  
The folder structure should look like this:  
```
Dyson Sphere Program/
├── doorstop_config.ini
├── winhttp.dll
├── BepInEx/
│   ├── plugins/
│   │   ├── nebula-NebulaMultiplayerMod/
│   │   │   ├── NebulaPatcher.dll
│   │   │   ├── NebulaWorld.dll
│   │   │   ├── NebulaModel.dll
│   │   │   ├── NebulaNetwork.dll
│   │   │   └── ... (other plugin files)
│   │   │
│   │   ├── nebula-NebulaMultiplayerModApi/
│   │   │   └── NebulaAPI.dll
```
5. Run the game. If you see a `Multiplayer` button in the main menu it means that the mod installation worked! Have fun!

### Side Notes

- The default port used to connect to the host is `8469`
- This means that the host must port forward the port `8469` for others to be able to connect to the game.
  - You can follow this [Minecraft port forwarding tutorial](https://www.youtube.com/watch?v=X75GbRaGzu8&ab_channel=TroubleChute) if you have no idea how to do that, just remember to use the port `8469`. Please note that we use **TCP** - not UDP, so you only need to open the ports for TCP.
