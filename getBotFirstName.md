# getBotFirstName Method:

Use this method to get your actual bot first name. 

## Example
```python
from python_telegram_api import telegram_bot_api

bot = telegram_bot_api.TelegramBotApi('xxxxxxxxxx:yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy')
print(bot.getBotFirstName())

>>> myTestBot
```