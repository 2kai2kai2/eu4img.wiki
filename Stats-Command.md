# /stats

**This command creates an image like the following and posts it into the channel from which the command was initially sent.**

![Example Image](https://cdn.discordapp.com/attachments/655980109676675072/812136817125490748/finalimg.png)

_Player names are covered in the above example, but yeah I'm Russia and I own London._

While Skanderbeg is a great option, it is not as easy for players to see some basic stats in, so stats will generate an image posted straight into your discord channel, while also automatically uploading to Skanderbeg for you.

That said, please note that all values are that of the last month. Significant changes in money may represent incidental events, payments, or other one-off values. Development does not include subjects.

### What do I need from my game?
An uncompressed (un-check compress in-game) `.eu4` save file. Do not edit the file, or there is a risk of the program failing to parse it. If you accidentally save it compressed, open the save in in-game and re-save as uncompressed.

### How to use

In Discord, find the channel that you want the stats image to be posted to. Run the command `/stats` 
You will receive a message via DM from the bot, requesting the uncompressed `.eu4` save file. There are two options for doing this:

a: If you have Discord Nitro with a 50mb file upload limit, you can directly send the uncompressed `.eu4` save file to the bot in the DM channel.

b: For the rest of us, send a direct link to the `.eu4` save file. The bot recommends a website from which you can do this: [https://www.file.io/](https://www.file.io/) Upload the save file, then click copy link and paste it into the DM channel.

![Example Upload](https://cdn.discordapp.com/attachments/655980109676675072/812138248154775632/demoupload.png)

Once this has been sent, the bot will prompt you to edit the players list.
For any players you want to remove from the list, type `remove [nation]` where `[nation]` is replaced by the nation's name or tag. 
For any players you want to add to the list, type `add [player], [nation]` where `[player]` and `[nation]` are the player name to include and the nation's name or tag, respectively.
When you are finished, type `done`.

The bot will then process for a bit, before sending your stats image to the channel you originally sent the command to. It will also send a link to a Skanderbeg page for the save, if specified in the original command.
At any time during this process, you can type `cancel` in the DM channel to cancel the process.