# Slack Bot Commands

The Slack bot allows users to remotely interact with the WinForms GUI and manage their trade requests.

## General Commands
- `$trade [set]` or `$t [set]`: Queues a trade using a Showdown Set.
- `$hidetrade [set]` or `$ht [set]`: Queues a trade without showing details in the public channel.
- `$egg [pkm]`: Trades an egg generated from the provided Pokémon name.
- `$dittoTrade [6IV] [Language] [Nature]`: Trades a Ditto with specific stats.
- `$itemTrade [item]`: Trades a Pokémon holding a specific item.
- `$batchTrade [sets]`: Queues multiple Pokémon trades at once.
- `$fixOT`: Fixes the OT/Nickname of a Pokémon shown in a trade if an advert is detected.
- `$medals`: Shows your current trade count and medal status.
- `$id`: Retrieves your numeric User ID and the current Channel ID for use in DudeBot configuration whitelists.

## Information Commands
- `$listevents`: Lists available event files.
- `$eventrequest [index]`: Requests a specific event Pokémon from the bot's library.

## Management Commands (Admin/Sudo Only)
- `$tradeList`: Lists all users currently in the trade queue.
- `$fixOTList`: Lists users in the FixOT queue.
- `$tradeUser [user]`: Queues a trade for a specific user.
- `$sudo [command]`: Executes a command with elevated privileges.
