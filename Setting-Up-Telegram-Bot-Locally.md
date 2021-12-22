# But First

Before you proceed here, it's important you clone this repository to your local machine and try running the following command to check if the scrapers run

```bash
python scrapers.py --state_code GJ
```

# Setting Up Telegram Bot

In order to replicate running the bot on your local machine, go through the following steps (these are also mentioned in the telegram website's documentation)

1. Create a telegram id [from here](https://telegram.org/)
2. Go to web.telegram.org to use the web interface
3. Chat with @BotFather by typing `/help` in the chat & follow the instructions to create a bot token
4. Once you get the bot token, start your command line terminal in the root directory of this repository and type the following
`export COVID_BOT_TOKEN=...` and add your token there
5. Then run `python start_bot.py` - you should have your bot up

In case step 4, does not run, you can directly enter the token value inside the `start_bot.py` file by the line where the value is being stored (Just make sure you don't push this file to the repo)