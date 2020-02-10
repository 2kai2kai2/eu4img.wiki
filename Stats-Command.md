## STATS

**This command creates an image like the following and posts it into the channel from which the command was initially sent.**
![](https://cdn.discordapp.com/attachments/655980109676675072/655980286852464670/final_6.png)
_Player names are covered in the above example._

While Scanderbeg is a great option, it is not as easy for players to see some basic stats in. This function allows for an image posted in your discord, as easily accessible as opening discord.

That said, please note that all values are that of the last month. Significant changes in money may represent incidental events, payments, or other one-off values. Development does not include subjects.

### What do I need from my game?
1. An uncompressed (un-check compress in-game) .eu4 save file. Do not edit the file, or there is a risk of the program failing to parse it. If you accidentally save it compressed, open the save in in-game and re-save as uncompressed.
2. A Political Mapmode screenshot. When on the political mapmode in-game, press f10. The screenshot will appear in your eu4 files. (/Documents/Paradox Interactive/Europa Universalis IV/Screenshots)
3. Depending on the eu4 version, a Players Mapmode screenshot. In different versions of the game, the screenshot button may not work on the players mapmode, so this may not be necessary. _(Currently, 1.29: Does not work)_

### How to use
In discord, find the channel that you want the stats image to be posted to. Type `$stats` where the `$` may be another character depending on the command character.
You will receive a message via DM on discord from the bot, requesting the uncompressed .eu4 save file. There are two options for doing this.

a: If you have Discord Nitro with a 50mb upload limit, you can directly send the uncompressed .eu4 save file to the bot. Just send as an attachment in the DM channel.

b: For the rest of us, send a direct link to the .eu4 save file. The bot provides a link to a website from which you can do this: https://www.filesend.jp/l/en-US/ where you can upload the save file, then, DO NOT click Copy Link.
Right click on the DOWNLOAD button and Copy Link Address from that. Paste it into the DM channel.
![](https://cdn.discordapp.com/attachments/655980109676675072/676298795343937537/unknown.png)


Next, once the save file is successfully parsed, the bot will prompt you to send the political mapmode screenshot. This one you can simply send as an attachment. Make sure that the map has not been edited and is in the .png format.

Once this has been sent, the bot will prompt you to edit the players list.
For any players you want to remove from the list, type `remove [nation]` where `[nation]` is replaced by the nation's name or tag. 
For any players you want to add to the list, type `add [player], [nation]` where `[player]` and `[nation]` are the player name to include and the nation's name or tag, respectively.
When you are finished, type `done`.

The bot will then process for a bit, before sending your stats image to the channel you originally sent the command to.
At any time during this process, you can type `$cancel` in the DM channel to cancel the process.