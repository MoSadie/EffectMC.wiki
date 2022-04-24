## Description

Stop a specific sound or stop all sounds. Will automatically search sound categories for the specified sound.

## Configuration Options

- Title (optional): An optional title to display on the key. Customize location and font using the T icon to the right of the text box.
- Minecraft IP (required): The address that the EffectMC mod is running on. (Example: `http://localhost:3000`)
- Sound: The sound of the name to stop, or `all` to stop all sounds.

## Example Configuration

![Screenshot of Elgato Stream Deck software with a action title, Minecraft IP, and Sound set for the Stop Sound action](https://github.com/MoSadie/EffectMC/raw/main/docs/img/stop-sound-config-example.png)

## In-Game Experience

Youtube Video:

[![Youtube Video](https://img.youtube.com/vi/Jtx0qMvYneY/0.jpg)](https://www.youtube.com/watch?v=Jtx0qMvYneY "Stop Sound Examples")

## Advanced: HTTP Request Information

An extra note on this one: While there are parameters for stopping based on category and sound, currently (as of v1.3.0) only stopping all or by sound name works. The `category` parameter can be safely ignored.

- Method: GET
- Endpoint: `/stopsound`
- Parameters:
  - `device`: Device ID (String)
  - `sound`: The resource location of the sound to stop. If `all`, stops all sounds instead. (String)