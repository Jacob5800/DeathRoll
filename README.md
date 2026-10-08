# DeathRoll

Plugin to help with a number of dice games.  
Also offers games like Tic-Tac-Toe and Minesweeper.

This is a maintained fork by Jacob5800, using the original DeathRoll code and assets with permission from SonyUSA, co-founder of the original project. The original project was created by Infiziert90, and its contributor credits are preserved below. This fork updates the plugin to Dalamud API 15 and .NET 10 while keeping the existing game modes.

## Build

Build with the .NET SDK and the Dalamud API 15 SDK installed:

```powershell
dotnet build .\DeathRoll.sln --configuration Release
```

See [CHANGELOG.md](CHANGELOG.md) for fork-specific changes.

## Install with Dalamud

In the Dalamud Plugin Installer (`/xlplugins`), open **Settings → Experimental → Custom Plugin Repositories** and add:

```text
https://github.com/Jacob5800/DeathRoll/releases/latest/download/pluginmaster.json
```

The repository feed and downloadable plugin package are published automatically when a version tag is pushed. Tag versions must match the `<Version>` in `DeathRoll/DeathRoll.csproj` (for example, `v1.5.6.0`).

## Modes
### Venue:
- Concise display of all concurrent players in a list-based format
- Supports multiple sorting types (min, max, nearest to)
- Highlight numbers based on regex matching

### DeathRoll:
- Supports multiple players
- Automatic checks to prevent number skipping

### Tournament (1v1 DeathRoll):
- Automatic bracket generation with byes to fill uneven
- Forfeit functionality if a player needs to leave

### Blackjack:
- Automatic reward calculation based on common rules
- Simplistic, or visual view of cards in play
- Automatic or manual player-based draw for cards

### Extra Features:
- Block or prevent players from partaking in any game
- Accept only /random or /dice commands

----

## Games
### Tic-Tac-Toe
- Play against your friends, or AI
- Easy, Medium, Hard
- 3x3, 4x4, 5x5

### Minesweeper
- Easy, Medium, Hard
- 8x8, 9x9, 16x16, 18x30
- Custom Games (planned)

More features are planned, following user feedback.

## Screenshots

### Venue
![venue](pics/RollTable.png)

### Tournament Bracket
![tournament](pics/Tournament.png)

### Blackjack Cards
![card](pics/Blackjack.png)

### Tic-Tac-Toe
![tictactoe](pics/TripleT.gif)

### Minesweeper
![minesweeper](pics/Minesweeper.gif)

### Highlight Config UI
![highlight](pics/Highlighting.png)

## Thanks to
BluBb_mADe, JudgeZarbi

Fonts used:  
[JetBrains Mono](https://github.com/JetBrains/JetBrainsMono)  
[Source Code Pro](https://github.com/adobe-fonts/source-code-pro)
