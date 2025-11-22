# Discord Ping Bot

## Overview
A simple Discord bot built with Node.js and Discord.js v14 that responds to the `/ping` slash command with "Pong!". The bot automatically registers slash commands on startup.

## Features
- `/ping` slash command that replies with "Pong!"
- Automatic slash command registration using Discord.js v14
- Environment-based bot token configuration for security

## Setup Instructions

### 1. Create a Discord Bot
1. Go to [Discord Developer Portal](https://discord.com/developers/applications)
2. Click "New Application" and give it a name
3. Go to the "Bot" section in the left sidebar
4. Click "Add Bot"
5. Under the bot's username, click "Reset Token" to get your bot token
6. **Important**: Copy this token immediately (you won't be able to see it again)

### 2. Configure Bot Permissions
1. In the Developer Portal, go to "OAuth2" > "URL Generator"
2. Under "Scopes", select:
   - `bot`
   - `applications.commands`
3. Under "Bot Permissions", select:
   - `Send Messages`
   - `Use Slash Commands`
4. Copy the generated URL at the bottom and open it in your browser
5. Select a server to add the bot to

### 3. Add Your Bot Token to Replit
1. In Replit, click on the "Secrets" tab (lock icon in the left sidebar)
2. Click "Add new secret"
3. Set the key as: `TOKEN`
4. Paste your Discord bot token as the value
5. Click "Add secret"

### 4. Run the Bot
The bot will start automatically. Once running, you should see:
- "Logged in as [BotName]#[discriminator]!"
- "Successfully registered application commands globally."

### 5. Test the Bot
1. Go to your Discord server where you added the bot
2. Type `/ping` in any channel
3. The bot should reply with "Pong!"

## Project Structure
- `index.js` - Main bot file with command handling and registration
- `package.json` - Node.js dependencies (discord.js v14, dotenv)
- `.env.example` - Example environment variable file with instructions
- `.gitignore` - Excludes node_modules and .env from version control

## Recent Changes
- 2025-11-22: Initial project setup with Discord.js v14
- 2025-11-22: Added /ping slash command with automatic registration
- 2025-11-22: Configured environment variable-based token management

## User Preferences
None specified yet.

## Troubleshooting

### Bot doesn't respond to /ping
- Wait a few minutes after the bot starts (slash commands can take time to register globally)
- Try kicking and re-inviting the bot to your server
- Make sure the bot has "Send Messages" and "Use Slash Commands" permissions

### "TOKEN environment variable is not set" error
- Make sure you've added the TOKEN secret in Replit's Secrets tab
- Verify the key is exactly "TOKEN" (case-sensitive)
- Restart the bot after adding the secret
