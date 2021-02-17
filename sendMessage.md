# sendMessage Method:

Use this method to send text messages. On success, the sent [Message](https://github.com/xSklero/python-telegram-api/wiki/Message) is returned.

| Parameter | Type     | Required | Description |
| --------- | -------- | -------- | ----------- |
| chat_id |Integer or String |Yes |Unique identifier for the target chat or username of the target channel (in the format <code>@channelusername</code>) |
| text |String |Yes |Text of the message to be sent, 1-4096 characters after entities parsing |
| parse_mode |String |Optional |Mode for parsing entities in the message text. See <a href="#formatting-options">formatting options</a> for more details. |
| entities |Array of [MessageEntity](https://github.com/xSklero/python-telegram-api/wiki/MessageEntity) |Optional |List of special entities that appear in message text, which can be specified instead of <em>parse_mode</em> |
| disable_web_page_preview |Boolean |Optional |Disables link previews for links in this message |
| disable_notification |Boolean |Optional |Sends the message <a href="https://telegram.org/blog/channels-2-0#silent-messages">silently</a>. Users will receive a notification with no sound. |
| reply_to_message_id |Integer |Optional |If the message is a reply, ID of the original message |
| allow_sending_without_reply |Boolean |Optional |Pass <em>True</em>, if the message should be sent even if the specified replied-to message is not found |
| reply_markup | [InlineKeyboardMarkup](https://github.com/xSklero/python-telegram-api/wiki/InlineKeyboardMarkup) or [ReplyKeyboardMarkup](https://github.com/xSklero/python-telegram-api/wiki/ReplyKeyboardMarkup) or [ReplyKeyboardRemove](https://github.com/xSklero/python-telegram-api/wiki/ReplyKeyboardRemove) or [ForceReply](https://github.com/xSklero/python-telegram-api/wiki/ForceReply) |Optional |Additional interface options. A JSON-serialized object for an <a href="https://core.telegram.org/bots#inline-keyboards-and-on-the-fly-updating">inline keyboard</a>, <a href="https://core.telegram.org/bots#keyboards">custom reply keyboard</a>, instructions to remove reply keyboard or to force a reply from the user. |

## Examples

### Simple text message
```python
from python_telegram_api import telegram_bot_api

bot = telegram_bot_api.TelegramBotApi('xxxxxxxxxx:yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy')
print(bot.sendMessage(390018332, 'text'))

>>> {'message_id': 643, 'from': {'id': 1312062785, 'is_bot': True, 'first_name': 'myTestBot', 'username': 'myTestBot'}, 'chat': {'id': 390018332, 'first_name': 'xSklero', 'username': 'xSklero', 'type': 'private'}, 'date': 1613580928, 'text': 'text'}
```
![Simple text message image](https://raw.githubusercontent.com/xSklero/python-telegram-api/main/images_for_wiki/send_message_examples/send_simple_text.PNG)

***

### Reply text message
```python
from python_telegram_api import telegram_bot_api

bot = telegram_bot_api.TelegramBotApi('xxxxxxxxxx:yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy')
print(bot.sendMessage(390018332, 'Hello, how are you doing?', reply_to_message_id=644))

>>> {'message_id': 645, 'from': {'id': 1312062785, 'is_bot': True, 'first_name': 'myTestBot', 'username': 'myTestBot'}, 'chat': {'id': 390018332, 'first_name': 'xSklero', 'username': 'xSklero', 'type': 'private'}, 'date': 1613581471, 'reply_to_message': {'message_id': 644, 'from': {'id': 390018332, 'is_bot': False, 'first_name': 'xSklero', 'username': 'xSklero', 'language_code': 'it'}, 'chat': {'id': 390018745, 'first_name': 'xSklero', 'username': 'xSklero', 'type': 'private'}, 'date': 1613581342, 'text': 'Hi'}, 'text': 'Hello, how are you doing?'}
```
![Reply text message image](https://raw.githubusercontent.com/xSklero/python-telegram-api/main/images_for_wiki/send_message_examples/send_reply_text.PNG)

***

### Text message with buttons
```python
from python_telegram_api import telegram_bot_api
from python_telegram_api import bot_utils

bot = telegram_bot_api.TelegramBotApi('xxxxxxxxxx:yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy')

button1 = bot_utils.getInlineKeyboardButtonWithUrl('Button 1', 'https://github.com/xSklero/python-telegram-api')
button2 = bot_utils.getInlineKeyboardButtonWithCallback('Button 2', '12')
button3 = bot_utils.getInlineKeyboardButtonWithSwichInline('Button 3', 'Use this bot!')
button4 = bot_utils.getInlineKeyboardButtonWithSwichInlineCurrentChat('Button 4', 'Use this bot!\n')

inline_keyboard = bot_utils.getInlineKeyboard([[button1, button2], [button3, button4]])

print(bot.sendMessage(390018332, 'This is a menu', reply_markup=inline_keyboard))

>>> {'message_id': 660, 'from': {'id': 1312062332, 'is_bot': True, 'first_name': 'myTestBot', 'username': 'myTestBot'}, 'chat': {'id': 390018332, 'first_name': 'xSklero', 'username': 'xSklero', 'type': 'private'}, 'date': 1613594982, 'text': 'This is a menu', 'reply_markup': {'inline_keyboard': [[{'text': 'Button 1', 'url': 'https://github.com/xSklero/python-telegram-api'}, {'text': 'Button 2', 'callback_data': '12'}], [{'text': 'Button 3', 'switch_inline_query': 'Use this bot!'}, {'text': 'Button 4', 'switch_inline_query_current_chat': 'Use this bot!\n'}]]}}
```
![Text message with buttons image](https://raw.githubusercontent.com/xSklero/python-telegram-api/main/images_for_wiki/send_message_examples/send_message_buttons.PNG)

***

### Custom keyboard with buttons

```python
from python_telegram_api import telegram_bot_api
from python_telegram_api import bot_utils

bot = telegram_bot_api.TelegramBotApi('xxxxxxxxxx:yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy')

button1 = bot_utils.getKeyboardButton('Simple')
button2 = bot_utils.getKeyboardButton('Contact', request_contact=True)
button3 = bot_utils.getKeyboardButton('Location', request_location=True)
button4 = bot_utils.getKeyboardButtonPoll('Poll', request_poll=bot_utils.getKeyboardButtonPollType())

reply_keyboard = bot_utils.getReplyKeyboard([[button1, button2], [button3, button4]])

print(bot.sendMessage(390018745, 'Press on these buttons', reply_markup=reply_keyboard))

>>> {'message_id': 668, 'from': {'id': 1312062332, 'is_bot': True, 'first_name': 'myTestBot', 'username': 'myTestBot'}, 'chat': {'id': 390018332, 'first_name': 'xSklero', 'username': 'xSklero', 'type': 'private'}, 'date': 1613600928, 'text': 'Press on these buttons'}
```
![Custom keyboard with buttons image](https://raw.githubusercontent.com/xSklero/python-telegram-api/main/images_for_wiki/send_message_examples/send_message_reply_keyboard.PNG)

***

### Force reply to message

```python
from python_telegram_api import telegram_bot_api
from python_telegram_api import bot_utils

bot = telegram_bot_api.TelegramBotApi('xxxxxxxxxx:yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy')

print(bot.sendMessage(390018745, 'Reply to this', reply_markup=bot_utils.getForceReply()))

>>> {'message_id': 678, 'from': {'id': 1312062332, 'is_bot': True, 'first_name': 'myTestBot', 'username': 'myTestBot'}, 'chat': {'id': 390018332, 'first_name': 'xSklero', 'username': 'xSklero', 'type': 'private'}, 'date': 1613600928, 'text': 'Reply to this'}
```
![Force reply image](https://raw.githubusercontent.com/xSklero/python-telegram-api/main/images_for_wiki/send_message_examples/send_message_force_reply.PNG)