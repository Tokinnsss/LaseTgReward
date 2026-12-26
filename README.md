# LaseTgReward

[Download 1.1.0](https://github.com/Tokinnsss/LaseTgReward/releases/tag/v1.1.0) · [Issues](https://github.com/Tokinnsss/LaseTgReward/issues)

Rewards for subscribing to your Telegram channel. Players link their account with a code, the bot checks the subscription, and the reward is given in the game.

## Features

- Account linking. The player gets a one-time code in the game and sends it to your bot. One Telegram account can be linked to only one player.
- Real subscription check. The bot checks one or several channels every time a reward is claimed, private channels included.
- One-time and repeatable rewards. A welcome kit, a daily bonus or anything else with its own cooldown.
- Flexible actions. Items, experience, console commands, random rewards with weights, money through Vault, groups through LuckPerms, including temporary ones.
- No cheating. The cooldown is counted for both the player and the Telegram account, so relinking does not reset it.
- Menu in the bot. Claim a reward, open the profile, check the subscription and unlink the account right in Telegram. All buttons and texts can be changed.
- Nothing is lost. If Telegram is unavailable or the inventory is full, the reward is not spent.
- Admin tools. Check, give, reset and unlink players, see the state of the bot and channels.
- PlaceholderAPI support (optional).

## Commands

- `/tg` — open the menu (also /telegram, /tgreward)
- `/tg link` — get a code to link Telegram
- `/tg reward [reward]` — claim one reward or everything available
- `/tg status` — link, subscription and cooldowns
- `/tg unlink confirm` — unlink Telegram
- `/tg help` — help
- `/lasetgreward status` — state of the bot and channels
- `/lasetgreward reload` — reload settings
- `/lasetgreward give <player> <reward>` — give a reward
- `/lasetgreward reset <player>` — reset a player's cooldowns
- `/lasetgreward unlink <player>` — unlink a player
- `/lasetgreward check <player>` — information about a player
Permissions: lasetgreward.use, .link, .unlink, .reward, .status (everyone by default), lasetgreward.admin, lasetgreward.admin.reload, .give, .reset, .unlink, .check (operators), lasetgreward.admin.* (all admin permissions).

## Placeholders

- %lasetgreward_linked%, %lasetgreward_telegram_name%, %lasetgreward_telegram_id%, %lasetgreward_available_<reward>%, %lasetgreward_cooldown_<reward>%

## Setup

- Create a bot with @BotFather and put its token into plugins/LaseTgReward/telegram.yml.
- Add the bot to your channel as an administrator and set the channel in the same file.
- Edit rewards.yml, then run /lasetgreward reload and /lasetgreward status.
- One bot token can be used by only one server. If the server cannot reach Telegram directly, set an HTTP proxy in telegram.yml.

## Notes

- Bedrock players get a window with buttons instead of chat buttons.
- Texts are in Russian and can be changed in messages.yml, gui.yml and telegram.yml.

## Requirements

- Paper or Purpur 26.3, tested on Purpur 26.3
- Java 25+
- Telegram bot (free, created with @BotFather)
- LuckPerms, PlaceholderAPI, Vault, Geyser-Spigot (optional)

## Downloads

This repository contains documentation and release files. Download the following assets from the release page.

- `LaseTgReward-1.1.0.jar`

## Gallery

![LaseTgReward 1](gallery/1.jpg)

![LaseTgReward 2](gallery/2.jpg)

![LaseTgReward 3](gallery/3.jpg)

## License

All Rights Reserved.
