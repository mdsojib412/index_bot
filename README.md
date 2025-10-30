# Telegram Link Indexer Bot

A Telegram bot that automatically indexes post links as soon as they are posted in a chat.

## Features

- Automatically indexes links shared in chats
- Instant indexing as soon as links are posted
- Search functionality to find previously indexed links
- Statistics to track the number of indexed links

## Setup Instructions

### Prerequisites

- Node.js (v12 or higher)
- npm (Node Package Manager)
- A Telegram account

### Step 1: Create a Telegram Bot

1. Open Telegram and search for [@BotFather](https://t.me/BotFather)
2. Start a chat with BotFather and send the command `/newbot`
3. Follow the instructions to create a new bot
4. Once created, BotFather will provide you with a **token** - save this for later use

### Step 2: Configure the Bot

1. Clone or download this repository
2. Install dependencies:
   ```
   npm install
   ```
3. Create a `.env` file in the project root with the following content:
   ```
   BOT_TOKEN=your_telegram_bot_token_here
   DB_PATH=./data/links.db
   ```
   Replace `your_telegram_bot_token_here` with the token you received from BotFather

### Step 3: Run the Bot

1. Start the bot:
   ```
   npm start
   ```
   Or for development:
   ```
   npm run dev
   ```
2. The bot should now be running and ready to use

## Usage

Add the bot to a group chat or start a private conversation with it.

### Available Commands

- `/start` - Show welcome message and initialize the bot
- `/help` - Display available commands
- `/search <query>` - Search for indexed links containing the query
- `/stats` - Show statistics about indexed links

### How It Works

1. Add the bot to a group chat or start a private conversation
2. Any message containing a URL will be automatically indexed
3. The bot will confirm when a link has been indexed
4. Use `/search <query>` to find previously indexed links

## Example

1. Send a message with a link: `Check out this website: https://example.com`
2. The bot will respond: `✅ Indexed link: https://example.com`
3. Later, you can search for it: `/search example`
4. The bot will show all indexed links matching your search term

## Troubleshooting

- If the bot doesn't respond, make sure it's running and the token is correct
- If links aren't being indexed, check that the bot has permission to read messages in the chat
- For group chats, ensure the bot has been added as a member

## License

This project is licensed under the MIT License - see the LICENSE file for details.