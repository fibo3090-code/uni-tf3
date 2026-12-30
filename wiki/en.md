**English** · [Français](https://github.com/fibo3090-code/uni-tf3/wiki/fr) · [Deutsch](https://github.com/fibo3090-code/uni-tf3/wiki/de) · [Español](https://github.com/fibo3090-code/uni-tf3/wiki/es) · [Italiano](https://github.com/fibo3090-code/uni-tf3/wiki/it) · [Nederlands](https://github.com/fibo3090-code/uni-tf3/wiki/nl) · [Polski](https://github.com/fibo3090-code/uni-tf3/wiki/pl) · [Português (Brasil)](https://github.com/fibo3090-code/uni-tf3/wiki/pt-br) · [Русский](https://github.com/fibo3090-code/uni-tf3/wiki/ru) · [日本語](https://github.com/fibo3090-code/uni-tf3/wiki/ja) · [한국어](https://github.com/fibo3090-code/uni-tf3/wiki/ko) · [简体中文](https://github.com/fibo3090-code/uni-tf3/wiki/zh-cn) · [繁體中文](https://github.com/fibo3090-code/uni-tf3/wiki/zh-tw)

# Uni: help and troubleshooting

**[Report a problem](https://github.com/fibo3090-code/uni-tf3/issues/new?template=en.yml)**

Uni is not released yet: this guide describes the first release. Names in *italics* are those of the game in English.

## The game crashes or freezes

1. Start the game again and load a save made **before** the problem. For the automatic saves: *Load Game*, then the settings icon on the card of your game.
2. If it happens again at the same moment, [look for the mod at fault](#fault).
3. In both cases, [send a report](#report) with the [crash files](#files). After a crash, Uni marks its button with a dot and offers to help you.

## The game does not start

1. **Check the game's files.** Steam: right-click the game, *Properties*, then the option that verifies the files. Epic: the three dots beside the game, *Verify*. GOG Galaxy: *Manage Installation*, *Verify / Repair*.
2. **Update the driver** of your graphics card.
3. **With the game closed, delete the `shader_cache` folder.** It is beside [`crash_dump`](#files), and the game makes it again. Delete nothing else there: your saves are in the same place.

## A saved game does not load

- **The *Load Game* button is grey:** a mod is probably missing. Click the settings icon on the card of the game, look at its list of mods, and subscribe to the missing one again.
- **The game crashes while loading:** turn all the mods off for this load, sign out of the *Mod Hub* and start the game again. This is only a test: **do not save over your game**, without its mods it can be damaged.

## Uni does not show up

- **Subscribing is not enough:** a mod is activated for each game. New game: the *Add Mods* tab, then *Activate*. Existing game: the settings icon on its card, then the list of mods.
- **Activate Uni: Core too.** Every other Uni mod needs it.
- **The download fails (error 20997):** in the *Mod Hub*, click your name, sign out, then sign in again.

<a name="fault"></a>

## Find the mod at fault

1. Start a **new game** with only the Uni mods. If the problem is there, it comes from Uni: send a report.
2. If it is not, turn your other mods on again, half of them at a time, until it comes back. The last half holds the mod at fault: divide it again.
3. Name this mod in your report, even if it is not Uni: two mods can get in each other's way. This also works when the game is slow.

<a name="files"></a>

## Find the crash files

In Uni's report window, **Open the crash folder**. Without Uni: the game's *Settings*, *Advanced*, *Open User Data Folder*, then the `crash_dump` folder. If the game does not open, look here:

| | |
|---|---|
| Steam, Windows | `C:\Program Files (x86)\Steam\userdata\<number>\3493540\local\crash_dump` |
| Steam, Linux | `~/.local/share/Steam/userdata/<number>/3493540/local/crash_dump` |
| Steam, macOS | `~/Library/Application Support/Steam/userdata/<number>/3493540/local/crash_dump` |
| GOG / Epic, Windows | `%APPDATA%\Transport Fever 3\crash_dump` |
| GOG, Linux | `~/.local/share/Transport Fever 3/crash_dump` |
| GOG / Epic, macOS | `~/Library/Application Support/Transport Fever 3/crash_dump` |

Take the newest `.json` file and the `.txt` file of the same time. Do it before you start the game again if you want `stdout.txt`: it is rewritten at every start.

**These files can contain the name of your Windows account.** Look for it and remove it before you send them, because reports are public.

## Remove Uni from a game

1. Open **Uni settings**, the **Remove Uni** tab, then **Prepare the removal**. Let the game run until Uni says that everything is ready.
2. Save, quit, then turn the Uni mods off for this game. The game will say that mods are missing: this is normal.

<a name="report"></a>

## Report a problem

1. In the game, open **Uni settings**, then **Report a problem** at the bottom. This button comes with the first release.
2. Say what went wrong. The game then gives you one address: copy it.
3. Open it in your browser. The form arrives in your language, already filled in: press **Create**.

**The form is empty?** In the game, press **Save the full report**, open `uni_report.lua` with Notepad and paste its text into the first box.

**On a console, or if the game does not open:** [open the form](https://github.com/fibo3090-code/uni-tf3/issues/new?template=en.yml) yourself. Add a photo of the report card, or write "none" in the first box.

**This page is public.** Everyone can read what you send.

### What the report contains

The game version, the language, the Uni mods and their version, other mods seen, the number of lines and vehicles, the time played, the settings you changed, the errors Uni caught, and what you wrote. The game shows you all of it before you copy it. It contains no name, no company and no saved game.

---

The problem also happens without any mod? Then it comes from the game: [Urban Games support](https://www.transportfever3.com/support/).
