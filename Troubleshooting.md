![Troubleshooting](https://raw.githubusercontent.com/turret001/OffGrid/main/images/10-troubleshooting.png)

Most problems announce themselves on the monitor, the Info card or a note over your head. Here is what each one means.

## When it says

| You see | Why | Do this |
| --- | --- | --- |
| `LOW BATT`, `LOAD SHED BACK AT N%` | The batteries reached their floor. | Wait for sun. Switch appliances off to bring N down. More batteries or panels mean fewer dark nights. |
| `BREAKER TRIP` | It tripped on a version before 2.10.0. | **Off-Grid › Reset the breaker**, once. It won't trip again. |
| Not wired to anything. Makes nothing. | No cable joins it to the system. | **Run cable from here**, then **Connect** on the controller or on a part already wired in. |
| Sky: under a roof | The array can't see the sky. | Move it outdoors. |
| Too far for one run of cable. | Longer than 12 tiles. | Chain through another array or bank, or move the parts closer. |
| Switch it off first | A running controller can't be moved. | **Off-Grid › Switch off**, then pick it up or rotate it. |
| Placed by somebody else | The owner lock on a server. | Ask the owner, their safehouse or an admin (see [Multiplayer](Multiplayer)). |
| `POWER REACH LIMITED` (LOADS page) | LG Extended Electricity's "Mod sets generator range" option cuts the game's generator range to 1 tile. | Turn that option and "Mod sets generator vertical range" off in its sandbox settings, then restart the server or reload your singleplayer save. |

## When something's off

| Problem | Why | Do this |
| --- | --- | --- |
| The panels make little | Clouds, winter, dust, snow, damage or a poor facing. | Read the array's **Info** card. Clean, sweep, repair, and face it south. |
| An appliance gets no power | The controller is off or starting up, or the appliance is more than 20 tiles away. | Switch it on and check **System monitor › LOADS**. |
| No Off-Grid menu | You are in a safehouse you don't belong to. | Ask one of its members. |
| The bank holds less in winter | Cold. A rack out in the weather loses most, a rack in a room much less. | Move the bank indoors. Above 15 C there is no penalty at all. |
| No equalise option | It only shows when a crate or Battery Bank has lost health. | Nothing. Sealed cabinets never need it. |
| `OffGrid: INCOMPLETE` in console.txt | Another mod is blocking Off-Grid's tiles or items. | Report it with that line and your mod list. |

## Reporting a bug

1. **With Error Magnifier:** open it, go to the **Mods** tab, pick **Off-Grid** and press **Copy**. That copies the
   error and Off-Grid's own report on your rig.
2. **Without it:** send `%UserProfile%\Zomboid\console.txt` right after it happens, before you restart. On a server,
   send the server's console log too.
3. Say whether it was **singleplayer or a server**, and list your **other mods**.

Post it in the [Bug Reports discussion](https://steamcommunity.com/workshop/filedetails/discussions/3789425624) on
Steam, or [open an issue](https://github.com/turret001/OffGrid/issues).

[Back to the guide list](Home)
