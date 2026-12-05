# Cutie - PikaNetwork Internal Stats API & Tablist Overlay

If you are looking for **overlays for Pika Network**, Cutie is an internal stats modification for Minecraft 1.8.9 that provides a far superior alternative. Instead of drawing ugly external screen overlays on top of your game window, Cutie acts as a native PikaNetwork overlay by rendering real-time statistics directly inside the Minecraft tab-list.

![Loader Menu](loader_preview.png)

> **Is this a cheat / bannable?**  
> Cutie is not a cheat. It acts purely as a stats viewer and offers zero gameplay advantages. Traditional Pika Network stats overlays have never been bannable.
> 
> That being said, Cutie works by injecting directly into Minecraft's memory so it can render the stats overlay right inside the native tablist. Because it injects like a traditional client modification, people might get banned if they are screenshared by staff. Besides screenshares though, you generally should not have any issues. Just keep the injection risk in mind and use it at your own will.

> **Denicker Usage**
>
> Cutie also includes an optional **Denicker** feature. Denicker should only be used on private servers that explicitly allow its use, your own servers, or authorized educational/testing environments. You are responsible for complying with the rules and terms of the server, client, platform, and software you are using. Do not use Denicker where it is prohibited.

## Supported Clients (1.8.9)
Cutie is built for **Minecraft 1.8.9** and natively supports:  

- <img src="https://www.google.com/s2/favicons?domain=polyfrost.org&sz=16" width="16" height="16"/> **OneClient**
- <img src="https://www.google.com/s2/favicons?domain=minecraft.net&sz=16" width="16" height="16"/> **Vanilla**
- <img src="https://www.google.com/s2/favicons?domain=minecraftforge.net&sz=16" width="16" height="16"/> **Forge**
- <img src="https://www.google.com/s2/favicons?domain=lunarclient.com&sz=16" width="16" height="16"/> **Lunar Client** (OptiFine & Forge)
- <img src="https://www.google.com/s2/favicons?domain=badlion.net&sz=16" width="16" height="16"/> **Badlion Client** (Badlion and Optifine)
- <img src="https://www.google.com/s2/favicons?domain=labymod.net&sz=16" width="16" height="16"/> **LabyMod** (Vanilla & Forge)
- <img src="https://www.google.com/s2/favicons?domain=cm-pack.pl&sz=16" width="16" height="16"/> **CM Client (Denicker Excluded)**

*Note: Other 1.8.9 clients may work, but the ones listed above are fully tested. Silent Client is not supported!*


---

## Setup & Loading Options

You can load Cutie using the standalone loader executable or inject the DLL manually using your own injector.

### Option 1: Standalone Loader (Recommended)
1. Download and extract `ExtractMe.zip` from the latest release.
2. Keep all of the files together in the same folder.
3. **Before running the loader, exclude the Cutie folder from Windows Defender.** You can either:
   - Run `Exclude_this_folder.bat` if you only want the Defender exclusion, or
   - Run `Set_startup_process.bat` if you also want Cutie to start automatically with Windows.
4. Launch `cutie-loader.exe` and your Minecraft client. It doesn't matter which order you open them in, the loader will wait in the background until MC is running.
5. The loader will automatically unpack the internal DLL and inject my in-game overlay.

*Note: You don't need to be in a world to inject, and you can do whatever you want in-game while waiting. Keeping the loader open after injection is not needed. If the stats don't inject in tab list while using a supported client, consider checking your JDK, its tested on JDK 8 and 17.*

If you use `Set_startup_process.bat`, the loader will start automatically with Windows, so you won't need to manually open it every time. If you only use `Exclude_this_folder.bat`, you will have to start the loader yourself.

### Option 2: Manual DLL Injection
1. Download `cutie.dll` from the release assets.
2. Inject `cutie.dll` into your game process using any standard 64-bit injector (e.g., Process Hacker).

---

## Antivirus False Positives

Because the loader reads game memory and injects code into Minecraft, **Windows Defender or other antivirus software might falsely flag `cutie-loader.exe` and delete it.** 

*Note: Fully turning off your antivirus is NOT recommended and completely unnecessary. Only exclude the specific folder you put the loader in.*

**Quick Fix for Windows Defender:**
1. Extract `ExtractMe.zip` and keep the files together in one folder.
2. Run `Exclude_this_folder.bat`, or run `Set_startup_process.bat` if you also want startup enabled.
3. Approve the prompt when asked.

The folder should be excluded **before running `cutie-loader.exe`**.

## Logs & Troubleshooting

If you run into injection issues, crashes, or rendering bugs with the stats overlay:
- **Loader Logs**: Saved in the folder where `cutie-loader.exe` was executed.
- **DLL Logs**: Saved at `%userprofile%\.cutie\log.txt`.

---

## Tablist Status Indicators

When viewing stats in-game or via the tab list overlay:
- **NICK**: Player is using a nickname. Can be denicked directly in tab-list.
- **OFF**: Player has hidden their stats on the API.
- **N/A**: Player stats are unavailable (e.g., brand-new account with 0 stats).

---

## Previews

Unlike traditional external overlays, configuring your stats display is done entirely in-game.

| In-Game ClickGUI | Display Settings |
| :---: | :---: |
| ![ClickGUI Configuration](clickgui_preview.png) | ![Stats API Config](stats_api_preview.png) |
| **Tablist Modification Injection** | **Stats API Module Configuration** |
| ![Tablist Injection](tablist_injection_preview.png) | ![Settings Interface](settings_preview.png) |

### Live Stats Tablist Display
![Stats Display](stats_display_preview.png)

---

## Usage & Legal Notice

Cutie and its features should only be used in environments where you have permission to use them, including private servers that explicitly allow their use, your own servers, or authorized educational/testing environments.

You are responsible for complying with the rules and terms of the server, client, platform, and software you use. Do not use Cutie or Denicker to bypass restrictions, obtain unauthorized access, interfere with services or users, or violate applicable laws, rules, or terms of service.

Third-party software, trademarks, APIs, assets, and other intellectual property referenced by this project remain the property of their respective owners. Cutie does not claim ownership of third-party intellectual property.

Nothing in this notice grants permission to use Cutie or Denicker on a server or service where their use is prohibited.

---

## Support
For bugs, compliments or questions, reach out on Discord: `linixie.`

---

### Credits & Acknowledgements
- [<img src="https://avatars.githubusercontent.com/u/1010356?s=32&v=4" width="16" height="16" />](https://github.com/nlohmann/json) **https://github.com/nlohmann/json** - JSON for Modern C++. 
- [<img src="https://avatars.githubusercontent.com/u/8225057?s=32&v=4" width="16" height="16" />](https://github.com/ocornut/imgui) **[Dear ImGui](https://github.com/ocornut/imgui)** - Bloat-free Immediate Mode Graphical User Interface for C++ with minimal dependencies.
- [<img src="https://github.com/YuriSizuku.png?size=32" width="16" height="16" />](https://github.com/YuriSizuku/OnscripterYuri) **[ONScripter-Yuri](https://github.com/YuriSizuku/OnscripterYuri)** - An enhanced ONScripter project porting to many platforms.
