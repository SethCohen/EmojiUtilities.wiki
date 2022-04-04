Welcome to the EmojiUtilities - A discord emoji utilities bot.

This documentation is the main source of documentation for bot command usage.


## Questions Or Need Help?
Come join the [Emoji Utilities Support Discord](https://discord.gg/XaeERFAVfb)!

## Frequently Asked Questions
1. ### Why are some commands greyed out?
Some commands rely on role permissions, specifically there are three kinds of commands: `Admin` Commands, `Manage Emojis & Stickers` Commands, and regular commands. Please refer to the table of contents of this wiki for what commands require what permissions.

2. ### Why are some commands greyed out even if I have the proper role with the proper permissions?
Your server may not have authed the bot to use the applications.commands scope, thus it can't access slash commands and apply permissions to roles. Please re-auth the bot with the latest bot invite and use [`/config togglecommand`](https://github.com/SethCohen/EmojiUtilities/wiki/Admin-Commands#config-togglecommand)  to fix role perms.

3. ### Why does /dancify only allow ~80 characters? 
Discord annoyingly parses emojis from a special string identifier pattern such as `<a(?):[name]:[id]>` into an actual emoji, e.g. `:a_:` for the dancing A emoji is actually a string of characters such as `<a:a_:900163710285381683>`. So, parsing one character in `/dancify` into an emoji becomes something like 25+ characters in the final message. And a discord message limit is only 2k characters.

4. ### Why doesn't the emoji usage tracking work/is inaccurate?
Most likely, the bot doesn't have access to view your channels. To detect emoji usage, the bot must be able to see the channel the emoji was posted in.

5. ### How to unlock a locked emoji?
If you locked an emoji to a specified role, you can copy the input from the emoji field from when you originally locked the emoji into the `/unlockemoji` command. e.g. `/unlockemoji emoji:<a:a_:900163710285381683>`
