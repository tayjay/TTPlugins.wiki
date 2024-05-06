This plugin adds modifiers that apply to a single round of the game making a change from a visual modification to full blown game modes.



## Commands
### Client
### `.vote`
A client command that lets the player vote for a if they want a modifier next round.
**Usage**: `.vote <name/random>
Using just `.vote` will display what modifier the player has voted for already if done so, and a list of all modifier names they can vote for.
Entering the name (soft matching so don't need to enter the full name) will vote for that modifier for next round.
Entering "random" will pick a random modifier from the list and vote for that. The user will be told what was voted for and they can run the command again if they don't like it. Votes are only counted once per player.

### `.lvl`
This command is used alongside the `LevelUp` modifier. It provides current information about themselves including their level, xp, currently active boosts, and list of previous boosts each level.

### RemoteAdmin
### Modifier

### LevelUp

## Modifiers
The following is a list of all modifiers currently in the plugin, and details about them.
- Description: A short in-game description of what the modifier does
- Impact: How much of a change does this make to the game; `Graphics, MinorGameplay, MajorGameplay, MajorGameplay`

### Blackout
- Description: The lights go out, plunging the facility into darkness.
- Impact: MinorGameplay
- Preloaded: No
- Aliases: "bo"
- Details
  - At the start of the round all lights turn off indefinitely
  - All players are given a light source
    - ClassD are given a lanturn
    - Scientists/Guards are given flashlights
  - Every 10 seconds (Default) a random light in the facility is turned on for a few seconds, then turned back off.
  - Tesla gates do not trigger by proximity in rooms where lights are turned off.

### BoneZone
- Description: 
- Impact: 
- Preloaded: 
- Aliases: 
- Details

### ExplosiveRagdolls
- Description: 
- Impact: 
- Preloaded: 
- Aliases: 
- Details

### FriendlyFire
- Description: 
- Impact: 
- Preloaded: 
- Aliases: 
- Details

### HealthBars
- Description: 
- Impact: 
- Preloaded: 
- Aliases: 
- Details

### Imposter
- Description: 
- Impact: 
- Preloaded: 
- Aliases: 
- Details

### Insurrection
- Description: 
- Impact: 
- Preloaded: 
- Aliases: 
- Details

### Keyless
- Description: 
- Impact: 
- Preloaded: 
- Aliases: 
- Details

### LevelUp
- Description: 
- Impact: 
- Preloaded: 
- Aliases: 
- Details

### MicroHIV
- Description: 
- Impact: 
- Preloaded: 
- Aliases: 
- Details

### MultiBall
- Description: 
- Impact: 
- Preloaded: 
- Aliases: 
- Details

### MysteryBox
- Description: 
- Impact: 
- Preloaded: 
- Aliases: 
- Details

### NoCassie
- Description: 
- Impact: 
- Preloaded: 
- Aliases: 
- Details
### NoDecontamination
### NoKOS
### NoScp914
### Paper
### Pills
### Puppies
### RadioSilent
### Rainbow
### RandomSpawnSize
### RogueAI
### Scp249

