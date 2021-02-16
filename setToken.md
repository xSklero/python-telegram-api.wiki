# setToken Method:

Use this method to set your actual bot token. 

## Example
```python
from python_telegram_api import telegram_bot_api

bot = telegram_bot_api.TelegramBotApi('xxxxxxxxxx:yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy')
bot.setToken('zzzzzzzzzz:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa')
print(bot.getToken())

>>> zzzzzzzzzz:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
```