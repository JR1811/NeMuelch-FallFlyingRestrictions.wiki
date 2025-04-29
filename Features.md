# FallFlyingRestrictions Wiki

Here, most of the features are explained in more depth.

Every restriction comes with its warning config value. They are not listed here, but their names in the config file should
be self-explanatory. If a restriction is being enforced, a warning will appear above the player's hotbar by default. The warning config values can be used to disable that feature. The actual warning text is located in the typical [language file](https://github.com/JR1811/NeMuelch-FallFlyingRestrictions/tree/1.21.1/src/main/resources/assets/fallflyingrestrictions/lang) so if you are working with datapacks, you can adjust the texts or add your own language support.

You can find your config file in your minecraft instance directory, `config/fallflyingrestrictions.json5`, where usually all other config files are located too. Json5 is being used to add comments to your config file.

## FallFlying Movement Changes

Changes to the fallflying behaviour (Elytra flight), when the Entity experiences bad weather (rain and thunder), are applied. An additional downforce is used to increase the difficulty of flying.

Flight height can also be restricted by applying a downforce too when a player exceeds a specified block height.

The global zone config values are explained further below in their own section.

#### Conditions

- Entity experiences rain or thunder while fallflying  (Elytra flight)
- No roof above head (flying in caves is possible with that!)
- Entity is above safe block height (makes it easier to land safely)
- Entity is flying too high

#### Config Entries

- `movementChanges` - enables fall flying altering movement feature
- `roofAboveHeadSafety` - enables additional check for sky being visible to the player
- `flightHeightSafety` - enables additional check for safety height, where flying is still considered "safe".
- `downforce` - amount of vertical pressure
- `safeBlockHeight` - safety height in blocks
- `flyingTooHigh` - enables additional check for player block height while flying
- `flyingHeightLimit` - max limit of the player's Y Block Coordinate. Above that value, the player experiences the down force
- `flyingTooHighDownForce` - <u>**separate**</u> amount of vertical pressure

## Blocked Player Inventory While Flying

Don't text and fly! ... or manage your pockets. 

When enabled, players can't open their inventories, while flying.

#### Conditions

- PlayerEntity is in fallflying state
- Player tries to open the inventory screen

#### Config Entries

- `inventoryBlock` - enables inventory blocking feature
- `blockedInventory` - toggles warning of a blocked inventory for the client

## Blocked Item Interactions While Flying

General item usage and item eating (incudes drinking) can be blocked while flying.
Since the rocket items are used alot while flying they are considered to be seperate from the general item usage.

#### Conditions

- Player is in fallflying state
- Player tries to interact with items

#### Config Entries

- `itemUsageBlock` - block item usage in general, besides rocket item usage
- `rocketUsageBlock` - blocks rocket item usage specifically
- `eatingBlock` - blocks item eating and drinking interactions

---

# Zone System

Zones can be specified to handle two different properties of fall flying:

- start flying (aka. take-off) - checks when a player tries to start flying
- interrupt flying - checks when a player tries to fly every tick

Local zones are stored in your world's persistent data.

## Global Zone

Those values are defined in the config file with `preventStartFlying` and `interruptFlying`. They apply everywhere, but local zones, which are created with commands, can override those values in their specified areas.

## Commands

Zones are created, checked and removed with the new `/flying zone restriction` commands. They can't be displayed visually, as of time of writing this, so use the print command to check which zones are active and where they are located.

### Add Zones

FallFlyingRestrictions currently uses its own region system. You can define **box** and **sphere** shapes.

Command: `/flying zone restriction add` ...

#### Box Shape

Uses two BlockPos arguments to define the bounds of the box. It specifies the two zone properties, which were explained earlier (start flying, interrupt flying) but also adds a property called `considerHeight`. This can be used to specify a region which doesn't check for the Y component of the BlockPos, essentially expanding the zone vertically infinitely.

Example: `/flying zone restriction add box 0 0 0 10 10 10 true false true` - adds a box zone, which includes a vertical check, prevents "start flying" but doesn't interrupt it if players already are coming in flying in the fall flying state.

#### Sphere Shape

Uses a BlockPos argument as the center of the zone and a double argument (for example 12.3) as the radius.

Example: `/flying zone restriction add sphere ~ ~ ~ 12.3 true false` - creates a spherical zone on the current position of the command execution (player or command block) with a radius of 12.3 and also disables only the "start flying".

### Print Zones

Used to display every existing zone and their properties.

`/flying zone restriction print`

Keep in mind that they won't display the bounds of the zone but only their `Center Position` and their volume instead.
This is Important since you will need to use the center position of zones to remove them later on!

The properties of the zone will only be printed if they are set to `true`.

### Remove Zones

`/flying zone restriction remove` removes every zone.

`/flying zone restriction remove 5 5 5` removes every zone with the `5 5 5` BlockPos as the `Center Pos`.
You can check out `Center Pos` of your zones with the `print` command.

# Notes

A compatibility with [Area-Lib](https://modrinth.com/mod/area_lib), and potentially [Area Tools](https://modrinth.com/mod/area-tools), is currently being considered. This would make this mod more lightweight (and probably also more performant). It would add visual displays of the zones and add more features, too. Right now, they don't support the active versions of FallFlyingRestrictions (1.20.1 and 1.21.1) yet but if this will ever happen FallFlyingRestrictions will most likely switch over to their zone management systems.
