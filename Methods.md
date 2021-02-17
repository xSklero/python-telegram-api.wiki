## Bot basics

| Name | Required Params | Return Type | Description |
| ---- | --------------- | ----------- | ----------- |
| [getToken()](https://github.com/xSklero/python-telegram-api/wiki/getToken) | None | String | Get your bot token |
| [setToken()](https://github.com/xSklero/python-telegram-api/wiki/setToken) | token | Boolean | Set your bot token |
| [getMe()](https://github.com/xSklero/python-telegram-api/wiki/getMe) | None | [User object](https://github.com/xSklero/python-telegram-api/wiki/User) | Get basic bot informations |
| [getBotUsername()](https://github.com/xSklero/python-telegram-api/wiki/getBotUsername) | None | String | Get your bot username |
| [getBotFirstName()](https://github.com/xSklero/python-telegram-api/wiki/getBotFirstName) | None | String | Get your bot first name |

## Updates

| Name | Required Params | Return Type | Description |
| ---- | --------------- | ----------- | ----------- |
| [getUpdates()](https://github.com/xSklero/python-telegram-api/wiki/getUpdates) | None | List | Get incoming updates |
| [getLastUpdateId()](https://github.com/xSklero/python-telegram-api/wiki/getLastUpdateId) | None | Integer | Get last update id |
| [setLastUpdateId()](https://github.com/xSklero/python-telegram-api/wiki/setLastUpdateId) | lastUpdateId | Boolean | Set last update id | 
| [setWebhook()](https://github.com/xSklero/python-telegram-api/wiki/setWebhook) | url | Boolean | Specify a url and receive incoming updates via an outgoing webhook | 
| [deleteWebhook()](https://github.com/xSklero/python-telegram-api/wiki/deleteWebhook) | None | Boolean | Delete actual webhook |
| [getWebhookInfo()](https://github.com/xSklero/python-telegram-api/wiki/getWebhookInfo) | None | [WebhookInfo object](https://github.com/xSklero/python-telegram-api/wiki/WebhookInfo) | Get actual webhook status |

## Send methods

| Name | Required Params | Return Type | Description |
| ---- | --------------- | ----------- | ----------- |
| [sendMessage()](https://github.com/xSklero/python-telegram-api/wiki/sendMessage) | chat_id, text | sent [Message](https://github.com/xSklero/python-telegram-api/wiki/Message) | Send text messages |

## Debug

| Name | Required Params | Return Type | Description |
| ---- | --------------- | ----------- | ----------- |
| [getDebugMode()](https://github.com/xSklero/python-telegram-api/wiki/getDebugMode) | None | Boolean | Get your debug mode |
| [setDebugMode()](https://github.com/xSklero/python-telegram-api/wiki/setDebugMode) | Boolean | Boolean | Set your debug mode |