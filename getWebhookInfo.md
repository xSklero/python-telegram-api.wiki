# getWebhookInfo Method:

Use this method to get current webhook status. Requires no parameters. On success, returns a [WebhookInfo](https://github.com/xSklero/python-telegram-api/wiki/WebhookInfo) object. If the bot is using [getUpdates](https://github.com/xSklero/python-telegram-api/wiki/getUpdates), will return an object with the url field empty.

## Example
```python
from python_telegram_api import telegram_bot_api

bot = telegram_bot_api.TelegramBotApi('xxxxxxxxxx:yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy')
bot.setWebhook('https://d846cca677ee.ngrok.io')
print(bot.getWebhookInfo())

>>> {'url': 'https://d846cca677ee.ngrok.io', 'has_custom_certificate': False, 'pending_update_count': 0, 'max_connections': 40, 'ip_address': 'xxx.xxx.xxx.xxx'}
```