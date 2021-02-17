# User Object
This object represents a Telegram user or bot.

| Field           | Type     | Description |
| --------------- | -------- | ----------- |
| id |Integer |Unique identifier for this user or bot |
| is_bot |Boolean |True, if this user is a bot |
| first_name |String |User\'s or bot\'s first name |
| last_name |String |<em>Optional</em>. User\'s or bot\'s last name |
| username |String |<em>Optional</em>. User\'s or bot\'s username |
| language_code |String |<em>Optional</em>. <a href="https://en.wikipedia.org/wiki/IETF_language_tag">IETF language tag</a> of the user\'s language |
| can_join_groups |Boolean |<em>Optional</em>. True, if the bot can be invited to groups. Returned only in [getMe](https://github.com/xSklero/python-telegram-api/wiki/getMe). |
| can_read_all_group_messages |Boolean |<em>Optional</em>. True, if <a href="https://core.telegram.org/bots#privacy-mode">privacy mode</a> is disabled for the bot. Returned only in [getMe](https://github.com/xSklero/python-telegram-api/wiki/getMe). |
| supports_inline_queries |Boolean |<em>Optional</em>. True, if the bot supports inline queries. Returned only in [getMe](https://github.com/xSklero/python-telegram-api/wiki/getMe). |