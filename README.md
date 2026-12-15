# RauvenGetTargetInfo

RauvenGetTargetInfo is a Guild Wars 2 addon for [Nexus](https://raidcore.gg/Nexus). It reads the target you have selected and shares it with your other addons, so they can, for example, show a roleplay bio for the player you clicked.

> [!WARNING]
> **This addon does not work in competitive modes, and never will.**
> To respect ArenaNet's rules for third-party tools, it switches itself off completely in PvP (including arenas and tournaments), World vs. World (including Edge of the Mists and the WvW lobby) and any other competitive map. There it reads nothing from the game and shares nothing with other addons.
>
> This is a hard limit, not a setting: there is no option to turn it back on. The addon only runs on maps it knows are PvE (open world, instances, story and tutorial maps). On any map it doesn't recognise, it stays off.

It has no window of its own. Install it when another addon asks for it.

**Test build.** Expect changes before 1.0.

## Installation

1. [Download RauvenGetTargetInfo.dll](https://github.com/rauven/GW2-RauvenGetTargetInfo/releases/latest/download/RauvenGetTargetInfo.dll) and put it in your `Guild Wars 2/addons/` folder.
2. Load **RauvenGetTargetInfo** in Nexus (Ctrl+O > Addons).

Nexus installs future updates for you. Every version is on the [releases page](https://github.com/rauven/GW2-RauvenGetTargetInfo/releases).

## What it shares

For the selected target:

- **Type:** player, NPC or object.
- **Players:** character name, race, gender, profession and level. NPC names are not available.
- **Position:** where the target is in the world, where it is on your screen, and whether it is inside your view.

None of this is available in competitive modes (see the warning above): there, other addons only see that no data is available.

To see what it reads, open its settings in Nexus and turn on **Debug > Show the target window**. A small window then follows your target on screen.

## How it works

The addon reads the game's memory and never changes it. It does not call game functions, send keys or use the internet beyond Nexus's own update check. Game updates can break it until a new version is out; it then shares nothing rather than wrong data.

## For addon developers

Data is shared through the Nexus DataLink `RAUVEN_TARGET_INFO`, a fixed 512-byte block that updates every frame. The Nexus event `RAUVEN_TARGET_CHANGED` is raised when the selection changes or clears; its payload is a pointer to the same structure, valid only during the callback.

In competitive modes, `Available` is 0 and the rest of the block is zeroed. Don't build features that depend on this data there; they will never get any.

```cpp
#include <cstdint>

typedef struct RauvenTargetInfo_t
{
	uint32_t Version;      // 1
	uint32_t Available;    // 1 when data is valid (0 in PvP/WvW, loading screens, errors)
	uint32_t HasTarget;    // 1 when something is selected
	uint32_t Kind;         // 0 none, 1 player, 2 NPC, 3 object
	uint64_t SelectionId;  // changes when the selected target changes; 0 = nothing selected
	uint32_t PlayerId;     // map-local player index (players only); not an account id
	uint32_t HasPosition;  // 1 when Position is valid
	float    Position[3];  // world position in MumbleLink metres (x, y up, z)
	char     Name[128];    // UTF-8 character name (players only), empty otherwise
	uint32_t Race;         // 0 Asura, 1 Charr, 2 Human, 3 Norn, 4 Sylvari; 0xFFFFFFFF unknown
	uint32_t Profession;   // 1..9, GW2 API numbering; 0xFFFFFFFF unknown
	uint32_t Level;        // 1..80; 0 unknown
	uint32_t Gender;       // 0 male, 1 female (players only); 0xFFFFFFFF unknown
	uint32_t HasScreen;    // 1 when ScreenX/Y are valid (target in front of the camera)
	uint32_t OnScreen;     // 1 when the target is inside the view (walls are not checked)
	float    ScreenX;      // screen pixels (ImGui display coordinates)
	float    ScreenY;
	uint8_t  Reserved[512 - 204];
} RauvenTargetInfo_t;
static_assert(sizeof(RauvenTargetInfo_t) == 512, "RauvenTargetInfo_t must be 512 bytes");
```

Reading it:

```cpp
auto info = (const RauvenTargetInfo_t*)APIDefs->DataLink_Get("RAUVEN_TARGET_INFO");
if (info && info->Version == 1 && info->Available && info->HasTarget && info->Kind == 1)
{
	// info->Name, info->Race, info->Profession, ...
}
```

Subscribing to changes:

```cpp
void OnTargetChanged(void* aArgs)
{
	auto info = (const RauvenTargetInfo_t*)aArgs; // copy what you need; don't keep the pointer
	if (info->HasTarget && info->Kind == 1) { /* a player was selected */ }
}
APIDefs->Events_Subscribe("RAUVEN_TARGET_CHANGED", OnTargetChanged); // unsubscribe on unload
```

- The pointer is null until this addon has loaded. Call `DataLink_Get` again later instead of only once at startup.
- Don't write to the block.
- The block always stays 512 bytes. New fields only take space from `Reserved`; check `Version` before reading.

## Help

For help or questions, contact **rubfer1988** on Discord.
