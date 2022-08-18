## Description
Display a message in the chat screen, as if a player sent a message. This message is displayed in a similar fashion to the /tellraw command in that no player is visibly attached to the message.

Note for 1.19 and up: The received message will show up as a 'system' message and will have a grey mark next to it.

## Configuration Options

- Title (optional): An optional title to display on the key. Customize location and font using the T icon to the right of the text box.
- Minecraft IP (required): The address that the EffectMC mod is running on. (Example: `http://localhost:3000`)
- Message: The message to show in chat. 

## Example Configuration

![Screenshot of Elgato Stream Deck software with a title, Minecraft IP, and message set for the Receive Chat Message action](https://github.com/MoSadie/EffectMC/raw/main/docs/img/receive-chat-message-config-example.png)

## In-Game Experience

Two seperate send chat message effects are triggered in this gif to give examples of receive a normal chat message and a message with custom formatting.

![Gif of the player staring at a tree. An in-game message pops up, saying "Hello world!". A second colorful message pops up, saying "Colors work! Others work as well: [giberish]"](https://github.com/MoSadie/EffectMC/raw/main/docs/img/receive-chat-message-example.gif)

## Advanced: HTTP Request Information

- Method: GET
- Endpoint: `/receivechat`
- Parameters:
  - `device`: Device ID (String)
  - `message`: The message to show in chat. (String)