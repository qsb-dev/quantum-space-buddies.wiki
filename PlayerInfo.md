# PlayerInfo
Stores references to all the gameobjects the player uses, and other state and things.

## Fields
### `uint` PlayerId {get;}
The player id of this player.
### `GameObject` Camera {get; set;}
The gameobject of the player camera. For a local player, this is the same as `Locator.GetPlayerCamera()`.
### `GameObject` Body {get; set;}
The gameobject of the player body. For a local player, this is the same as `Locator.GetPlayerTransform().gameObject`.

### `GameObject` ProbeBody {get; set;}
The gameobject of the player's probe.
### `QSBProbe` Probe {get; set;}
The QSBProbe attached to the player's probe.
### `QSBFlashlight` Flashlight
The flashlight of the player.
### `QSBTool` Signalscope
The signalscope of the player.
### `QSBTool` Translator
The translator of the player.
### `QSBTool` ProbeLauncher
The probe launcher of the player.

### `PlayerHudMarker` HudMarker {get; set;}
The hud marker attached to the player.
### `string` Name {get; set;}
The name of the player.
### `bool` IsReady {get; set;}
The ready state of the player. Players are ready once their `PlayerCameraSync` has finished it's local init.
### `int` CurrentDialogueID {get; set;}
The index of the `CharacterDialogueTree` in `WorldRegistry.OldDialogueTrees` that the player is currently in conversation with. Set to -1 when not in a conversation. 
### `GameObject` CurrentDialogueBox {get; set;}
Reference to the instance of the dialoguebox prefab currently above the player. Always null for local players. Null when remote players are not in a conversation.
### `State` State {get; set;}
Stores flags relating to the player.
- None = 0
- Flashlight = 1 (If the player has the flashlight on)
- Suit = 2 (If the player is wearing a suit)
- ProbeLauncher = 4 (If the player is holding the probe launcher)
- Signalscope = 8 (If the player is holding the signalscope)
- Translator = 16 (If the player is holding the translator)
- ProbeActive = 32 (If the player's probe has been fired)

## Methods
### `void UpdateState(State state, bool value)`
Updates the correct flag in the field `State` to the value.
### `void UpdateStateObjects()`
Goes through the flashlight, probe launcher, translator etc. and equips/unequips based on the current state of the field `State`. Does nothing if the current input mode is `InputMode.None`.
### `bool GetState(State state)`
Gets the value of the flag in the field `State`.
