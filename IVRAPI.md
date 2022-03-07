The `IVRAPI` interface contains the upper-level of the API. It currently contains two functions:

`getVRPlayer(PlayerEntity player)`: Gets an instance of IVRPlayer for the specified player, or `null` if the player is not in VR.

`playerInVR(PlayerEntity player)`: Returns `true` if the player is in VR, or `false` if they are not. Runs more quickly than `getVRPlayer(player) != null`.