# getLastUpdateId Method:

Use this method to get lastUpdateId attribute. 

## Example
```python
from python_telegram_api import telegram_bot_api

bot = telegram_bot_api.TelegramBotApi('xxxxxxxxxx:yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy')
bot.getUpdates()
print(bot.getLastUpdateId())

>>> 919631952
```