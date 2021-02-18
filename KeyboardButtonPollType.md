# KeyboardButtonPollType Object

This object represents type of a poll, which is allowed to be created and sent when the corresponding button is pressed.

| Field           | Type     | Description |
| --------------- | -------- | ----------- |
| type | String | Optional. If quiz is passed, the user will be allowed to create only polls in the quiz mode. If regular is passed, only regular polls will be allowed. Otherwise, the user will be allowed to create a poll of any type. |

## Utils

### getKeyboardButtonPollType()
Returns KeyboardButtonPollType object

```python
from python_telegram_api import bot_utils

request_poll=bot_utils.getKeyboardButtonPollType(type="quiz")

print(request_poll)

>>> {'type': 'quiz'}
```