# deleteWebhook Method:

Use this method to remove webhook integration if you decide to switch back to getUpdates. Returns True on success.

| Parameter | Type     | Required | Description |
| --------- | -------- | -------- | ----------- |
| drop_pending_updates    | Boolean | Optional | Pass True to drop all pending updates (default true) |

## Example
```python
from python_telegram_api import telegram_bot_api

bot = telegram_bot_api.TelegramBotApi('xxxxxxxxxx:yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy')
print(bot.deleteWebhook())

>>> True
```