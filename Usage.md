# Usage Guide

This guide explains how to use various commands and features of the Mod Mail Bot.

## Commands

### `!ignore` and `!qignore`

To ignore a user and prevent their messages from appearing in the mod mail channel:

- `!ignore user_id [reason]`: Ignores the user with the given ID. Optionally, you can provide a reason.
- `!qignore user_id [reason]`: Ignores the user quietly, without sending them a notification.

### `!unignore`

To reverse the ignore status for a user:

- `!unignore user_id`: Unignores the user with the given ID.

### `!fixgame`

To reset the bot's game presence:

- `!fixgame`: Resets the bot's game presence.

### `!m`

To mention the last user whose message triggered the bot:

- `!m`: Mentions the last user.

### `!r`

To reply to the last user whose message triggered the bot:

- `!r message_content`: Replies to the last user with the provided message content.

### `!r user_id message_content`

To reply to a specific user:

- `!r user_id message_content`: Replies to the user with the specified ID.

## Example Usage

1. Ignore a user:
   - `!ignore 123456789012345678 Spamming`

2. Unignore a user:
   - `!unignore 123456789012345678`

3. Fix the bot's game presence:
   - `!fixgame`

4. Mention the last user:
   - `!m`

5. Reply to the last user:
   - `!r Thanks for reaching out!`

6. Reply to a specific user:
   - `!r 987654321098765432 Your message has been received.`

For additional details on each command and its options, refer to the command-specific documentation.

For information on setting up your bot and running it, refer to the [Installation Guide](./Installation).