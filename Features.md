## FallFlying Movement changes

Changes to the fallflying behavior (Elytra flight), when the Entity experiences bad weather (rain and thunder), are applied. An additional downforce is used to increase the difficulty of flying.

#### Conditions

- Entity experiences rain or thunder while fallflying  (Elytra flight)
- No roof above head (flying in caves is possible with that!)
- Entity is above safe block height (makes it easier to land safely)

#### Config entries

- `movementChanges` - enables fallflying altering movement feature
- `roofAboveHeadSafety` - enables additional check for sky being visible to the player
- `flightHeightSafety` - enables additional check for safety height, where flying is still considered "safe".
- `downforce` - amount of vertical pressure
- `safeBlockHeight` - safety height in blocks
- `modifiedMovement` - toggles warning of bad weather condition for the client

## Blocked Player Inventory while flying

Don't text and fly! ... or manage your pockets. 

When enabled, players can't open their inventories, while flying.

#### Conditions

- PlayerEntity is in fallflying state
- Player tries to open the inventory screen

#### Config entries

- `inventoryBlock` - enables inventory blocking feature
- `blockedInventory` - toggles warning of a blocked inventory for the client