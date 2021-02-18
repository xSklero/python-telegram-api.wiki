# KeyboardButton Object

This object represents one button of the reply keyboard. For simple text buttons String can be used instead of this object to specify text of the button. Optional fields request_contact, request_location, and request_poll are mutually exclusive.

| Field           | Type     | Description |
| --------------- | -------- | ----------- |
| text |String |Text of the button. If none of the optional fields are used, it will be sent as a message when the button is pressed |
| request_contact |Boolean |<em>Optional</em>. If <em>True</em>, the user's phone number will be sent as a contact when the button is pressed. Available in private chats only |
| request_location |Boolean |<em>Optional</em>. If <em>True</em>, the user's current location will be sent when the button is pressed. Available in private chats only |
| request_poll | [KeyboardButtonPollType](https://github.com/xSklero/python-telegram-api/wiki/KeyboardButtonPollType) |<em>Optional</em>. If specified, the user will be asked to create a poll and send it to the bot when the button is pressed. Available in private chats only |

***
![Custom keyboard with buttons image](https://raw.githubusercontent.com/xSklero/python-telegram-api/main/images_for_wiki/send_message_examples/send_message_reply_keyboard.PNG)
***

## Utils

### getKeyboardButton()
Returns simple KeyboardButton object

```python
from python_telegram_api import telegram_bot_api
from python_telegram_api import bot_utils

bot = telegram_bot_api.TelegramBotApi('xxxxxxxxxx:yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy')

button1 = bot_utils.getKeyboardButton('Simple')
button2 = bot_utils.getKeyboardButton('Contact', request_contact=True)
button3 = bot_utils.getKeyboardButton('Location', request_location=True)

print(button1, button2, button3)

>>> {'text': 'Simple', 'request_contact': False, 'request_location': False}, {'text': 'Contact', 'request_contact': True, 'request_location': False}, {'text': 'Location', 'request_contact': False, 'request_location': True}
```

### getKeyboardButtonPoll()
Returns poll KeyboardButton object

```python
from python_telegram_api import telegram_bot_api
from python_telegram_api import bot_utils

bot = telegram_bot_api.TelegramBotApi('xxxxxxxxxx:yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy')

button4 = bot_utils.getKeyboardButtonPoll('Poll', request_poll=bot_utils.getKeyboardButtonPollType())

print(button4)

>>> {'text': 'Poll', 'request_poll': {'type': ''}}
```