# setLastUpdateId Method:

Use this method to set lastUpdateId attribute. 

## Example
```python
from python_telegram_api import telegram_bot_api

bot = telegram_bot_api.TelegramBotApi('xxxxxxxxxx:yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy')
bot.setLastUpdateId(919631922)
print(bot.getLastUpdateId())

>>> 919631922
```