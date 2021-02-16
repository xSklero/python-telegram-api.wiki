# Update Object

This object represents an incoming update.
At most one of the optional parameters can be present in any given update.

| Field           | Type     | Description |
| --------------- | -------- | ----------- |
| update_id       | Integer  | The update's unique identifier. Update identifiers start from a certain positive number and increase sequentially. This ID becomes especially handy if you're using [Webhooks](https://github.com/xSklero/python-telegram-api/wiki/setWebhooks), since it allows you to ignore repeated updates or to restore the correct update sequence, should they get out of order. If there are no new updates for at least a week, then identifier of the next update will be chosen randomly instead of sequentially. |
| message         | [Message](https://github.com/xSklero/python-telegram-api/wiki/Message)  | Optional. New incoming message of any kind — text, photo, sticker, etc. |
| edited_message  | [Message](https://github.com/xSklero/python-telegram-api/wiki/Message)  | Optional. New version of a message that is known to the bot and was edited |
| channel_post    | [Message](https://github.com/xSklero/python-telegram-api/wiki/Message)  | Optional. New incoming channel post of any kind — text, photo, sticker, etc. |
| edited_channel_post  | [Message](https://github.com/xSklero/python-telegram-api/wiki/Message)  | Optional. New version of a channel post that is known to the bot and was edited |
| inline_query  | [InlineQuery](https://github.com/xSklero/python-telegram-api/wiki/InlineQuery)  | Optional. New incoming inline query |
| chosen_inline_result  | [ChosenInlineResult](https://github.com/xSklero/python-telegram-api/wiki/ChosenInlineResult)  | Optional. The result of an inline query that was chosen by a user and sent to their chat partner. Please see documentation on the [feedback collecting](https://core.telegram.org/bots/inline#collecting-feedback) for details on how to enable these updates for your bot. |
| callback_query  | [CallbackQuery](https://github.com/xSklero/python-telegram-api/wiki/CallbackQuery)  | Optional. New incoming callback query |
| shipping_query  | [ShippingQuery](https://github.com/xSklero/python-telegram-api/wiki/ShippingQuery)  | Optional. New incoming shipping query. Only for invoices with flexible price |
| pre_checkout_query  | [PreCheckoutQuery](https://github.com/xSklero/python-telegram-api/wiki/PreCheckoutQuery)  | Optional. New incoming pre-checkout query. Contains full information about checkout |
| poll  | [Poll](https://github.com/xSklero/python-telegram-api/wiki/Poll)  | Optional. New poll state. Bots receive only updates about stopped polls and polls, which are sent by the bot |
| poll_answer | [PollAnswer](https://github.com/xSklero/python-telegram-api/wiki/PollAnswer)  | Optional. A user changed their answer in a non-anonymous poll. Bots receive new votes only in polls that were sent by the bot itself. |
