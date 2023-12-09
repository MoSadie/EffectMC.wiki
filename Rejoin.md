## Description

Rejoins the current server or world.

Useful for refreshing you skin after using the [Set Skin](set-skin) effect.

## Configuration Options

- Title (optional): An optional title to display on the key. Customize location and font using the T icon to the right of the text box.
- Minecraft IP (required): The address that the EffectMC mod is running on. (Example: `http://localhost:3000`)

## Example Configuration

![Screenshot of Elgato Stream Deck software with a action title and Minecraft IP set for the Rejoin action](https://github.com/MoSadie/EffectMC/raw/main/docs/img/rejoin-config-example.png)

## In-Game Experience

### Singleplayer

![Gif of the player staring at an overword, in singleplayer. Then the screen switches to a loading screen and the player is loaded into the same world.](https://github.com/MoSadie/EffectMC/raw/main/docs/img/rejoin-world-example.gif)

### Multiplayer

![Gif of the player staring at a beach with a sign on it saying "On a server". Then the screen switches to a connecting screen and the player is loaded into the same server.](https://github.com/MoSadie/EffectMC/raw/main/docs/img/rejoin-server-example.gif)

## Advanced: HTTP Request Information

- Method: GET
- Endpoint: `/rejoin`
- Parameters:
  - `device`: Device ID (String)