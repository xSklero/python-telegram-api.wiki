# getMe Method:

A simple method for testing your bot's auth token. 
Requires no parameters. 

Returns basic information about the bot in form of a [User](https://github.com/xSklero/python-telegram-api/wiki/User) object.

## Example
```python
from python_telegram_api import telegram_bot_api

bot = telegram_bot_api.TelegramBotApi('xxxxxxxxxx:yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy')
print(bot.getMe())

>>> {"id":1312062766,"is_bot":true,"first_name":"myTextBot","username":"myTextBot","can_join_groups":true,"can_read_all_group_messages":false,"supports_inline_queries":false}
```