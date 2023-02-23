Requires a role with `Manage Emojis And Stickers` permissions.

- ### emojisteal
    - `/emojisteal emoji: <emoji> optional:name: <name>`
    - Takes in a discord emoji from another server and uploads it to your server. Randomly generates a name if one is
      not given. If user does not have Nitro, `/uploademoji` may be the better command instead.
    - Note: `/copysteal` has been renamed to `/emojisteal` 
  <details>
    <summary>Example</summary>

  ![](https://i.imgur.com/VsfavtA.gif)
  </details>
- ### removeunused
    - `/removeunused number: <number>`
    - Removes however many - as specified by user - of the least used emojis from the server.
  <details>
    <summary>Example</summary>

  ![](https://i.imgur.com/xp6crXx.gif)
  </details>
- ### renameemoji
    - `/renameemoji emoji: <emoji> name: <name>`
    - Renames a given emoji with a new name given in command.
  <details>
    <summary>Example</summary>

  ![](https://i.imgur.com/msJTwMz.gif)
  </details>
- ### stickerfy
    - `/stickerfy url: <url> name: <name> tag: <unicode emoji>`
    - Takes in a url to `.gif` image, applies some image editing if needed (Such as compression, resizing, etc),
      converts the image to an `.apng` and attempts to upload it to server as a sticker.
  <details>
    <summary>Example</summary>

  ![](https://i.imgur.com/8Ah2bmU.gif)
  </details>
- ### uploademoji
    - `/uploademoji url: <url> optional:name: <name>`
    - Takes in a url to either a `.gif`, `.jpg`, or `.png`, applies some image editing if needed (Such as compression,
      resizing, etc), and attempts to upload it to server as an emoji.
  <details>
    <summary>Example</summary>

  ![](https://i.imgur.com/SL47Py5.gif)
  </details>
- ### stickersteal
    - `/stickersteal messageid: <url> tag: <unicode discord emoji> optional:name: <name>`
    - Steals a sticker by message id and uploads it to your server.
  <details>
    <summary>Example</summary>

  ![](https://i.imgur.com/iBnHYPl.gif)
  </details>