# ReplyKeyboardMarkup Object

This object represents a custom keyboard with reply options.

| Field           | Type     | Description |
| --------------- | -------- | ----------- |
| keyboard |Array of Array of [KeyboardButton](https://github.com/xSklero/python-telegram-api/wiki/KeyboardButton) |Array of button rows, each represented by an Array of [KeyboardButton](https://github.com/xSklero/python-telegram-api/wiki/KeyboardButton) objects |
| resize_keyboard |Boolean |<em>Optional</em>. Requests clients to resize the keyboard vertically for optimal fit (e.g., make the keyboard smaller if there are just two rows of buttons). Defaults to <em>false</em>, in which case the custom keyboard is always of the same height as the app's standard keyboard. |
| one_time_keyboard |Boolean |<em>Optional</em>. Requests clients to hide the keyboard as soon as it's been used. The keyboard will still be available, but clients will automatically display the usual letter-keyboard in the chat – the user can press a special button in the input field to see the custom keyboard again. Defaults to <em>false</em>. |
| selective |Boolean |<em>Optional</em>. Use this parameter if you want to show the keyboard to specific users only. Targets: 1) users that are @mentioned in the <em>text</em> of the [Message](https://github.com/xSklero/python-telegram-api/wiki/Message) object; 2) if the bot's message is a reply (has <em>reply_to_message_id</em>), sender of the original message.<br><br><em>Example:</em> A user requests to change the bot's language, bot replies to the request with a keyboard to select the new language. Other users in the group don't see the keyboard. |

***
![Custom keyboard with buttons image](https://raw.githubusercontent.com/xSklero/python-telegram-api/main/images_for_wiki/send_message_examples/send_message_reply_keyboard.PNG)
***

## Utils

### getReplyKeyboard()
Returns ReplyKeyboardMarkup object

```python
from python_telegram_api import telegram_bot_api
from python_telegram_api import bot_utils

bot = telegram_bot_api.TelegramBotApi('xxxxxxxxxx:yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy')

button1 = bot_utils.getKeyboardButton('Simple')
button2 = bot_utils.getKeyboardButton('Contact', request_contact=True)
button3 = bot_utils.getKeyboardButton('Location', request_location=True)
button4 = bot_utils.getKeyboardButtonPoll('Poll', request_poll=bot_utils.getKeyboardButtonPollType())

reply_keyboard = bot_utils.getReplyKeyboard([[button1, button2], [button3, button4]])

print(reply_keyboard)

>>> {'keyboard': [[{'text': 'Simple', 'request_contact': False, 'request_location': False}, {'text': 'Contact', 'request_contact': True, 'request_location': False}], [{'text': 'Location', 'request_contact': False, 'request_location': True}, {'text': 'Poll', 'request_poll': {'type': ''}}]], 'resize_keyboard': False, 'one_time_keyboard': False, 'selective': False}
```