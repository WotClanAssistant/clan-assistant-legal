# Clan Assistant privacy policy template

Every Discord server runs its own copy of Clan Assistant, so each one needs its own privacy policy. This template describes what every copy does. To use it:

1. Replace everything in [square brackets] with your own details.
2. Delete the parts marked *(optional)* for features your copy doesn’t use.
3. Publish it where anyone can read it without signing in, such as GitHub Pages or a Google Doc shared with anyone who has the link.
4. Put the link in your bot’s page in the Discord Developer Portal (General Information, Privacy Policy URL) and in the bot’s settings, so `/register` links to it.
5. Update it, and its date, whenever you turn on a feature or change how you run the bot.

You can copy and change this template freely. It isn’t legal advice, so have someone qualified check your finished policy if you can.

---

## [Server name]: Clan Assistant privacy policy

*Effective date: [date] · Last updated: [date]*

### Who runs this copy of Clan Assistant

Clan Assistant is an independent Discord bot for World of Tanks clans. It isn’t made by or connected with Wargaming, Discord, Unicum.gg or Tomato.gg. This policy covers the copy that [who runs it, such as “the server owner”] runs for [Server name] and its clans, [clan tags]. It runs on [their own computer / a server they rent from (provider)], and its data stays there. Clan Assistant’s developer doesn’t receive or see any of this copy’s data.

### What the bot stores

The bot keeps these records about people, in one database file:

| Record | What’s in it | Where it comes from | Who it’s about |
| --- | --- | --- | --- |
| Roster entry | Wargaming account ID, in-game name, clan, clan rank, date joined the clan | Wargaming’s public clan rosters | Every member of the server’s active clans, registered or not |
| Discord link | Your Discord user ID, the Wargaming account it’s linked to, whether you or an officer linked it, and when. If you enter them, also how many Tier X and Tier XI tanks you have and when you entered that, and up to 2 tank classes you play | `/register`, or an officer’s `/link`. Tank counts and classes come from `/tanks`, and classes can also come from an officer’s `/setclass`, or from your vote in a tank class poll | Members who are linked |
| Waiting registration | The in-game name you typed, your Discord user ID, and when you asked | `/register`, when Wargaming hasn’t listed your name in the clan yet (it can take up to 24 hours) | Members waiting to be linked |
| Maneuvers departure *(optional)* | When you left, the clan you left, your in-game name and rank, and your Discord user ID | Leaving a clan while officers have Maneuvers mode on | Linked members who leave during Maneuvers or clan wars |
| Temporary voice channel *(optional)* | The channel’s ID, the Discord user ID of the member who owns it, and when it was made | Joining the server’s “Join to create” voice channel | Members who have a temporary voice channel |
| Poll | The question and answers, the poll’s channel and message, when it ends, whether it’s anonymous, and the Discord user ID of the officer who posted it | Posting a poll with `/poll` | Officers who post a poll |
| Poll vote | Your Discord user ID, the answers you picked, and when | Voting in a poll that an officer posted with `/poll` | Members who vote in a poll |
| Lookups | Your Discord user ID, and for each player you look up: their Wargaming account ID, in-game name and server region, how many times you looked them up, and when you last did. At most 100 players | Looking up a player with `/userstats` | People who look up players, and the players they look up |

It also notes facts about itself, such as when it last checked each clan and which version of the bot it last ran, which hold nothing about people.

The bot keeps one safety copy of that database file on the same computer, in case the file is lost or damaged. It replaces the copy each time it starts, stops or restarts, and once a day while it runs.

### What the bot never stores or sends

- **Stats.** When someone in the server runs `/userstats`, the bot fetches the stats from [Unicum.gg / Tomato.gg] and shows them once. [With Unicum.gg: first, it asks Unicum to read that player’s newest battles from Wargaming.] When someone runs `/clanstats`, it fetches the clan’s stats from Unicum.gg and shows them once. It doesn’t keep the stats. It only counts which players each person looks up, as the table above says.
- **Tank lists.** When someone looks up a player, or an officer runs `/clanlinked`, the bot gets from Wargaming the tanks each player has played, counts the Tier X and XI ones, shows the numbers once, and keeps nothing.
- **Messages.** The bot doesn’t read or save what people write in the server.
- **Direct messages.** The bot never sends DMs. Welcome messages are posted in the server.
- **Who is in voice** *(optional)*. The bot sees who joins and leaves voice channels, so it knows when to make a temporary channel and when one is empty, but it doesn’t record who was in which channel or for how long. It never joins a voice channel itself.
- **Logs.** Its activity shows in the bot’s window and isn’t saved to a file.

### Why the bot keeps data, and who sees it

The bot uses its records only to help run the clans:

- It tells officers when someone joins or leaves a clan, changes rank or in-game name, or moves between the server’s clans. These alerts go to an officers-only channel and never ping anyone.
- It shows officers which Discord account belongs to which player.
- It shows how many Tier X and XI tanks a player has, from the count they enter with `/tanks` and from what Wargaming shows they’ve played, and the tank classes they play: to everyone in the server who looks up that player, and to officers for the whole clan.
- It links members who registered before Wargaming listed them, as soon as their name shows up.
- When you have looked up the same player more than 3 times, it suggests that name to you while you type in `/userstats`. Nobody else gets your suggestions.
- *(optional)* When a linked member leaves a clan, it takes that clan’s roles off them in Discord and gives them the guest role. Discord’s audit log records each change.
- *(optional)* It gives a linked member the Discord role for their clan rank, and takes off the roles of their other ranks when their rank changes. Discord’s audit log records each change.
- *(optional)* When an officer presses its Update nickname button, it sets a linked member’s Discord nickname to their in-game name.
- *(optional)* While officers have Maneuvers mode on, it lets members who leave for an event keep their roles, and after 30 days asks officers whether to remove them.
- *(optional)* It welcomes new clan members with a post in the clan’s welcome channel, mentioning only the new member.
- *(optional)* When anyone in the server joins the “Join to create” voice channel, it makes them their own voice channel, lets them rename, limit or lock it with `/voice`, and deletes it once it has been empty for a minute.
- When an officer posts a poll with `/poll`, it counts the votes and shows the results. Unless the officer makes the poll anonymous, anyone who can see the poll can see who voted for each answer, as in Discord’s own polls. An anonymous poll shows nobody who voted for what, but the bot still keeps each vote with your Discord user ID, so you can change or remove it. In a tank class poll, your vote also sets the tank classes in your link, if you have one, and the poll says so.

Officers see this data through officer-only commands and in the alerts channel, except the lookups: no command shows anyone which players you look up. Everyone in the server who looks up a player sees their tank counts and classes, but not which Discord account they’re linked to. [Who runs it] can also see the database file on [their computer / the rented server]. Nobody sells, rents or shares it, and it isn’t used for advertising or to build profiles of people.

### Other services the bot uses

The bot sends each one only what a feature needs:

| Service | What the bot sends | When |
| --- | --- | --- |
| Discord | Its messages, commands and replies | Whenever the bot is running. Discord’s privacy policy covers your use of Discord itself |
| Wargaming | Clan IDs, account IDs and in-game names | Every half hour to read the clans’ rosters, when someone looks up a player, and when an officer runs `/clanlinked` |
| [Unicum.gg / Tomato.gg] | [Unicum.gg: a player’s in-game name and server region / Tomato.gg: a player’s account ID and server region] | When someone runs `/userstats` [With Unicum.gg: first to ask Unicum to refresh that player, then for the stats] |
| Unicum.gg | A clan’s tag and server region | When someone runs `/clanstats` |
| GitHub | Nothing about members: only the bot’s own version number | Once a day, to check whether a newer version of Clan Assistant is out |

Wargaming, Unicum.gg[, Tomato.gg] and GitHub run their own services under their own terms.

### How long data is kept, and how to have it removed

Everything the bot holds about you is deleted when you leave the server’s clans, usually within an hour. The bot confirms a departure on two checks in a row before deleting anything. Temporary voice channels, polls, poll votes and lookups follow their own rules instead, as listed below. The safety copy can still hold deleted data until the bot replaces it, which takes at most a day while the bot runs.

*(optional)* The exception is Maneuvers mode, which officers turn on during Maneuvers and clan wars, when members often play for another clan for a while. If you leave while it’s on, your link stays, with a note of when you left, until you come back or, 30 days after you left, an officer chooses to remove or keep your roles. Then the note and the link are deleted.

While a clan’s roster checks are paused, the bot doesn’t see who leaves that clan. What it stores about the clan stays until the checks run again, or until the clan is removed from the bot’s settings.

- **Discord link:** deleted when you leave all of the server’s clans, when you leave the Discord server (even while the bot is off), or when an officer removes it with `/unlink`. Your tank counts and classes are part of your link and are deleted with it, and also if an officer links you to a different player. You can change them with `/tanks` at any time. If you remove your vote in a tank class poll, the classes it set stay in your link until you or an officer change them.
- **Roster entry:** deleted when you leave all of the server’s clans, or when your clan is removed from the bot’s settings.
- **Waiting registration:** deleted once you’re linked, after 48 hours if your name hasn’t shown up by then, when you run `/register` again, when you leave the Discord server, or when an officer removes it with `/unlink`.
- **Maneuvers departure** *(optional)*: deleted when you come back to one of the server’s clans, when an officer chooses to remove or keep your roles, when you leave the Discord server, or when an officer removes your link with `/unlink`.
- **Poll:** deleted with its votes 30 days after it ends. The poll’s message stays in the channel with its final counts, without the voters’ names.
- **Poll vote:** deleted 30 days after the poll ends, or when you leave the Discord server. While the poll is open, you can change your vote or remove it yourself.
- **Lookups:** each player is deleted 90 days after you last looked them up. All of them are deleted with your Discord link, when you leave the Discord server, or when an officer removes them with `/unlink`.
- **Temporary voice channel** *(optional)*: deleted when the channel is deleted, a minute after the last person leaves it, or when the bot next starts if it was off. If the owner leaves while others are still in it, one of them becomes the owner.

To have your data removed or corrected, ask any officer. They can remove your link, with your tank counts and classes, your lookups, or a waiting registration straight away with `/unlink`, fix a link with `/link`, or change your classes with `/setclass`. You can correct your own tank counts and classes by running `/tanks` again. Your roster entry stays while you’re in one of the clans, because it’s public clan information the bot rereads from Wargaming every half hour.

### How the data is protected

- The database file, its safety copy and the bot’s keys are on [their computer / the rented server][, whose drive is encrypted].
- The bot’s Discord token and service keys are kept in a private settings file that is never shared or published.
- Officer commands only work for officer roles, and the bot checks the role itself as well.
- If anyone ever gets into the data without permission, [who runs it] will tell the affected members and Discord.
- [Who runs it] is responsible for keeping [their computer / the rented server], the bot token, the keys and the data safe. Clan Assistant’s developer doesn’t run this copy and isn’t responsible for its security.

### Contact, reporting problems, and changes

For any question, data request or problem with the bot, message an officer or [who runs it] in [Server name], or [email address or other contact]. [Who runs it] reviews every report about the bot. You can also report anything to Discord.

- **Age:** Clan Assistant is meant for members of [Server name]’s clans and isn’t directed at children under 13.
- **Changes:** this policy is updated whenever the bot starts handling data differently. The date at the top shows the current version, and bigger changes are announced in [Server name].
