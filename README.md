# Angel
An improvement mod for Arcana Heart 3 LOVEMAX SIXSTARS!!!!!! XTEND

## Installation
Download from [the releases page](https://github.com/super-continent/Angel/releases/latest) and place `dinput8.dll` into your `ArcanaHeart3LMSS/` install folder.

In order to prevent rare crashes when loading into a match, it's recommended to apply a Large Address Awareness patch to AALib.exe, such as [4GB Patch](https://ntcore.com/4gb-patch/).

## Features
### Better Online Play
- Player Match lobbies and Ranked Match now use rollback versus modded players
- Player Match lobbies with modded players now have a quick rematch option, with adjustable set length limit
- Delay-based netcode is used as a fallback versus unmodded opponents
- Unmodded players can spectate modded rollback matches
- "Save replay?" prompt now has a 10-second timer which automatically selects "No" and returns to lobby, so modded players can never accidentally stall lobbies by going AFK
- Entering Network mode is now faster, with initialization being 3 seconds faster, and the Steam cloud sync popup notice no longer displaying upon entry
### Better Offline Play
- The controller button binding menu now allows players to press the buttons they want to bind in the sequence displayed on screen, without blocking the other players ability to bind controls
- Versus mode now displays a menu after each battle, allowing players to rematch, go to character select, or go to the main menu
### More Display Menu Options
- Borderless fullscreen mode
- Windowed resolutions now go past 1080p
- Rendering now optionally uses the resolution of the game window to reduce sprite scaling artifacts
- VSync is now optional
### Custom Palettes
- Palette editor which allows overriding character/arcana palettes with custom colors
- Custom palettes sync between players in online lobbies (opt-in)
### Improved Replays
- Replays are now stored in a custom format, which uses over 99% less storage on average
- Replays are automatically converted to the new format upon launch, with a backup folder containing the original files
- The limit of 99 replays has been removed
- Saved replay files now have more descriptive names
- Replays can now be configured to automatically save or be skipped
### Extra Training Mode Tools
- Hitbox display
- Pause and frame advance hotkeys
- Save/Load state hotkeys
- Hide battle HUD option
- Game speed adjustment options for practicing at a slower pace
## Credits
Thanks to [Armonté](https://github.com/Armonte) for doing much of the work that was needed to implement rollback and quick rematch

Thanks to XeNO for providing info used to create the hitbox viewer
