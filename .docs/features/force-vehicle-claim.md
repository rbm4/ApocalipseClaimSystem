# Force-claim a spawned vehicle

Build 42.19 exports `forceClaimVehicle` from the `VehicleClaim_ServerCommands`
Lua module. Add `VehicleClaimSystem` to the calling mod's `require` list in
`mod.info` and call the API from server Lua after the vehicle has been added to
the world and has a square.

```lua
local VehicleClaimServer = require "VehicleClaim_ServerCommands"

-- vehicle is the BaseVehicle returned by your spawn code.
local hash, reason = VehicleClaimServer.forceClaimVehicle(
    vehicle, "76561198012345679", "PlayerName"
)
if not hash then
    print("[MyVehicleSpawner] Claim failed: " .. reason)
end
```

- `vehicle` is the live server `BaseVehicle`.
- On Steam servers, `ownerID` can be a decimal SteamID64 string or the number
  returned by ClaimSystem's `VehicleClaim.getPlayerSteamID(player)`. Pass a
  string when taking an ID from storage or RCON. The API converts it to the same
  Lua representation used by the installed claim checks.
- On installations where ClaimSystem uses usernames as owner IDs, pass the
  exact in-game username as `ownerID`.
- `ownerName` is the owner's in-game username for display. The function works
  without an online player object, player proximity, or a free claim slot.

Success returns the stable vehicle hash. Repeating the call for the same owner
returns the existing hash and preserves the claim timestamp and access list.
The caller handles key distribution if it wants to provide a key.

Failure returns `nil` and one of these reason strings.

| Reason | Meaning |
| --- | --- |
| `serverOnly` | The call ran outside the multiplayer server. |
| `vehicleNotLoaded` | The argument was missing, was a different type, or had no world square. |
| `invalidOwner` | The owner identity or display name was missing or invalid. |
| `alreadyClaimed` | A different owner already holds the vehicle claim. |
| `initializationFailed` | ClaimSystem could not create or resolve a vehicle hash. |

The claim is written to `VehicleClaimRegistry` and mirrored into the vehicle's
`ModData` during the call. ClaimSystem syncs both through its existing channels,
and the game writes them to disk through its normal save lifecycle. The vehicle
database export follows the configured native-file or PostgreSQL queue.
