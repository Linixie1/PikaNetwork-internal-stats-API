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

You can load Cutie with the standalone loader or inject the DLL yourself using your own injector.

### Option 1: Standalone Loader (Recommended)
1. Download `cutie-loader.exe` from the latest release.
2. Put `cutie-loader.exe` in its own folder.
3. Run `cutie-loader.exe`. It will automatically download the latest `cutie.dll` and wait in the background for Minecraft.
4. Start Minecraft 1.8.9 normally. It doesn't matter which order you open them in.

*Note: You don't need to be in a world to inject, and you can close the loader once it finishes injecting. If stats don't show up in the tab list on a supported client, check your Java runtime. It's tested on JDK 8, 17, and 25, so anything using a standard HotSpot JVM should work fine.*

### Option 2: Manual DLL Injection
1. Download `cutie.dll` from the latest release assets.
2. Inject `cutie.dll` into your Minecraft process using any standard 64-bit injector (like Process Hacker or System Informer).

---

## Antivirus False Positives

Because `cutie-loader.exe` injects a DLL into Minecraft's memory and isn't signed, Windows Defender or other antivirus software might flag or delete it.

*Note: Don't turn off your antivirus completely. If it gets blocked, only exclude the folder you put Cutie in.*

**If Windows Defender flags it, add a folder exclusion:**
1. Open **Windows Security** > **Virus & threat protection**.
2. Under **Virus & threat protection settings**, click **Manage settings**.
3. Scroll down to **Exclusions** and click **Add or remove exclusions**.
4. Click **Add an exclusion** > **Folder**, then pick the folder where you put `cutie-loader.exe`.

---

## Troubleshooting

Cutie should work out of the box on any supported 1.8.9 client. If it doesn't inject or you run into crashes or rendering issues:
- Make sure you're running one of the supported 1.8.9 clients listed above.
- Check that Windows Defender or your antivirus didn't block or delete `cutie-loader.exe` or `cutie.dll`.
- Make sure your client is using a standard HotSpot JVM (tested on JDK 8, 17, and 25).

If it still acts up on a supported setup, reach out on Discord (`linixie.`).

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
For compliments or questions, reach out on Discord: `linixie.`

---

### Credits & Acknowledgements
- [<img src="https://avatars.githubusercontent.com/u/1010356?s=32&v=4" width="16" height="16" />](https://github.com/nlohmann/json) **https://github.com/nlohmann/json** - JSON for Modern C++. 
- [<img src="https://avatars.githubusercontent.com/u/8225057?s=32&v=4" width="16" height="16" />](https://github.com/ocornut/imgui) **[Dear ImGui](https://github.com/ocornut/imgui)** - Bloat-free Immediate Mode Graphical User Interface for C++ with minimal dependencies.
- [<img src="https://github.com/YuriSizuku.png?size=32" width="16" height="16" />](https://github.com/YuriSizuku/OnscripterYuri) **[ONScripter-Yuri](https://github.com/YuriSizuku/OnscripterYuri)** - An enhanced ONScripter project porting to many platforms.
