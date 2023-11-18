# Configuration

The mod mail bot requires a configuration file to set up various parameters. Follow the instructions below to configure your bot.

## Configuration File: `config.ini`

Create a file named `config.ini` in the root directory of the bot. Use the following template and replace the placeholders with your actual configuration values.

```ini
[Main]
token = YOUR_DISCORD_BOT_TOKEN
playing = Your Custom Playing Status
command_prefix = !

[channel_id]
channel_id = YOUR_MODMAIL_CHANNEL_ID

[AntiSpam]
messages = 5
seconds = 10

[Main]
anonymous_staff = true
```

### Configuration Options:

- **Main Section:**
  - `token`: Your Discord bot token.
  - `playing`: The custom playing status of the bot.
  - `command_prefix`: The prefix used for bot commands.

- **channel_id Section:**
  - `channel_id`: The ID of the mod mail channel.

- **AntiSpam Section:**
  - `messages`: Number of messages triggering anti-spam measures.
  - `seconds`: Cooldown period in seconds.

- **Main Section (again):**
  - `anonymous_staff`: Set to `true` if you want staff messages to be anonymous.

## Example Configuration

```ini
[Main]
token = your_bot_token_here
playing = Playing Mod Mail
command_prefix = !

[channel_id]
channel_id = 123456789012345678

[AntiSpam]
messages = 5
seconds = 10

[Main]
anonymous_staff = true
```

Make sure to save the `config.ini` file with your actual configuration values before running the bot.

For additional information on each configuration option, refer to the [complete configuration details](./Configuration-Guide).