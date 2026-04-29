# Project Setup Instructions

## Installation Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/s6dmdf6zrd-a11y/fiunka-style.git
   ```
2. Navigate to the project directory:
   ```bash
   cd fiunka-style
   ```
3. Install dependencies:
   ```bash
   npm install
   ```

## Environment Variables Setup
Create a `.env` file in the root directory of the project with the following variables:

```env
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
OTHER_ENV_VAR=value
```

Replace `your_telegram_bot_token` with the token you receive.

## How to Get Telegram Bot Token
1. Open Telegram and search for the BotFather.
2. Start a chat with BotFather and use the command `/newbot`.
3. Follow the instructions and you will receive your bot token.

## Deployment Guide
1. Ensure your environment variables are set up correctly.
2. Build your project:
   ```bash
   npm run build
   ```
3. Deploy using your preferred method (e.g., Heroku, AWS, etc.).
4. Make sure to check your deployment logs for issues.

-----