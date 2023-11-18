# Mod Mail Bot

Welcome to the Mod Mail Bot project! This bot is designed to facilitate efficient communication between moderators and users via direct messages.

## Table of Contents

1. [Introduction](#introduction)
2. [Features](#features)
3. [Getting Started](#getting-started)
    - [Prerequisites](#prerequisites)
    - [Installation](#installation)
4. [Configuration](#configuration)
    - [config.ini](#configini)
    - [schema.sql](#schemasql)
5. [Usage](#usage)
    - [Commands](#commands)
    - [Ignoring Users](#ignoring-users)
6. [Contributing](#contributing)
7. [License](#license)
8. [Acknowledgments](#acknowledgments)

## Introduction

The Mod Mail Bot is a Discord bot that simplifies the communication process between moderators and users. It provides a clean interface for handling messages, ignoring users, and managing attachments.

## Features

- Direct message communication
- Anti-spam measures
- User ignoring functionality
- Anonymous staff messaging
- Efficient handling of attachments

## Getting Started

### Prerequisites

Before you begin, ensure you have the following:

- Python (version specified in `requirements.txt`)
- Discord API Token
- SQLite database

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/shankypedia/mod-mail-bot.git
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Configure the bot (refer to [Configuration](#configuration)).

## Configuration

### config.ini

The `config.ini` file contains essential configurations for the bot. Modify it with your Discord API token, channel IDs, and other settings.

Example `config.ini`:

```ini
[Main]
token = YOUR_DISCORD_TOKEN
playing = Playing a game
channel_id = 123456789

[AntiSpam]
messages = 5
seconds = 10
```

### schema.sql

The `schema.sql` file sets up the SQLite database. Run this script to initialize the database with the required tables.

Example `schema.sql`:

```sql
-- Your schema.sql content here
```

## Usage

### Commands

- `!ignore` or `!qignore`: Ignore a user.
- `!unignore`: Unignore a user.
- `!fixgame`: Reset the bot's game presence.

### Ignoring Users

To ignore a user, use the `!ignore` command followed by the user's ID. For example:

```bash
!ignore 123456789 Reason for ignoring
```

## Contributing

Contributions are welcome! Please follow the guidelines in [CONTRIBUTING.md](CONTRIBUTING.md).

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Thanks to the Discord.py library.
- Inspiration from other open-source projects.

---