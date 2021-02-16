# setDebugMode Method:

Use this method to set debug mode. When True all responses from Telegram APIs are printed to console.

Set it to True when you need to see Telegram APIs' error messages.

## Example
```python
from python_telegram_api import telegram_bot_api

bot = telegram_bot_api.TelegramBotApi('xxxxxxxxxx:yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy')
bot.setDebugMode(True)
bot.getUpdates() # This will print the response from Telegram APIs

>>> {'ok': True, 'result': [{'update_id': 919631952, 'message': {'message_id': 633, 'from': {'id': 390018745, 'is_bot': False, 'first_name': 'xSklero', 'username': 'xSklero', 'language_code': 'it'}, 'chat': {'id': 390018745, 'first_name': 'xSklero', 'username': 'xSklero', 'type': 'private'}, 'date': 1613514310, 'text': 'test'}}]}
```