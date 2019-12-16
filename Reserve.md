## Reservations

**This function creates a system for reserving countries, turning a channel into a reservation channel.**

> How to reserve: $reserve [nation]

> To unreserve: $delreserve

> Current players list:

> @Player1: France

> @Player2: Austria

> @Player3: Castile

> @Player4: Ottomans

![](https://cdn.discordapp.com/attachments/655980109676675072/655987829796503584/img.png)
_Each taken country's capital is crossed off on the map._

This allows for easy reservations without risk of confusion, multiple reservations, or random spam in a reservation channel.

### Setup
Simply type `$new` (with `$` replaced by your command character) into whatever channel you want to turn into a reserve channel. The bot will delete all messages sent to that channel, but will take the following commands to edit its display (shown above).

### Use
_(all commands should have `$` replaced with your command character)_

`$reserve [nation]` : Will reserve a nation for the player typing it, with `[nation]` replaced by whatever they are reserving. If you have already reserved, your reservation will be replaced. You cannot reserve something another person has reserved.

`$delreserve` : Will delete the player's reservation.

`$help` : Will show all commands this user can use, via DM. 

### Admin Commands
_(all commands should have `$` replaced with your command character)_
These are accessible to everybody with at least the rank given in the settings.

`$admres [nation] [@discorduser]` : Will reserve a nation on behalf of a mentioned player or replace their reservation if already reserved.

`$admdelres [@discorduser]` : Will delete a reservation on behalf of a mentioned player.

`$end` : Will stop the bot's management of the channel. Messages will no longer be deleted, reserve-channel-specific commands will not be parsed, but the bot's messages in the channel will remain. This should be used when the game starts and no more reservations will be accepted.