# Message Object

This object represents a message.

| Field           | Type     | Description |
| --------------- | -------- | ----------- |
| message_id |Integer |Unique message identifier inside this chat |
| from | [User](https://github.com/xSklero/python-telegram-api/wiki/User) |<em>Optional</em>. Sender, empty for messages sent to channels |
| sender_chat | [Chat](https://github.com/xSklero/python-telegram-api/wiki/Chat) |<em>Optional</em>. Sender of the message, sent on behalf of a chat. The channel itself for channel messages. The supergroup itself for messages from anonymous group administrators. The linked channel for messages automatically forwarded to the discussion group |
| date |Integer |Date the message was sent in Unix time |
| chat | [Chat](https://github.com/xSklero/python-telegram-api/wiki/Chat) |Conversation the message belongs to |
| forward_from | [User](https://github.com/xSklero/python-telegram-api/wiki/User) |<em>Optional</em>. For forwarded messages, sender of the original message |
| forward_from_chat | [Chat](https://github.com/xSklero/python-telegram-api/wiki/Chat) |<em>Optional</em>. For messages forwarded from channels or from anonymous administrators, information about the original sender chat |
| forward_from_message_id |Integer |<em>Optional</em>. For messages forwarded from channels, identifier of the original message in the channel |
| forward_signature |String |<em>Optional</em>. For messages forwarded from channels, signature of the post author if present |
| forward_sender_name |String |<em>Optional</em>. Sender's name for messages forwarded from users who disallow adding a link to their account in forwarded messages |
| forward_date |Integer |<em>Optional</em>. For forwarded messages, date the original message was sent in Unix time |
| reply_to_message | [Message](https://github.com/xSklero/python-telegram-api/wiki/Message) |<em>Optional</em>. For replies, the original message. Note that the Message object in this field will not contain further <em>reply_to_message</em> fields even if it itself is a reply. |
| via_bot | [User](https://github.com/xSklero/python-telegram-api/wiki/User) |<em>Optional</em>. Bot through which the message was sent |
| edit_date |Integer |<em>Optional</em>. Date the message was last edited in Unix time |
| media_group_id |String |<em>Optional</em>. The unique identifier of a media message group this message belongs to |
| author_signature |String |<em>Optional</em>. Signature of the post author for messages in channels, or the custom title of an anonymous group administrator |
| text |String |<em>Optional</em>. For text messages, the actual UTF-8 text of the message, 0-4096 characters |
| entities |Array of [MessageEntity](https://github.com/xSklero/python-telegram-api/wiki/MessageEntity) |<em>Optional</em>. For text messages, special entities like usernames, URLs, bot commands, etc. that appear in the text |
| animation | [Animation](https://github.com/xSklero/python-telegram-api/wiki/Animation) |<em>Optional</em>. Message is an animation, information about the animation. For backward compatibility, when this field is set, the <em>document</em> field will also be set |
| audio | [Audio](https://github.com/xSklero/python-telegram-api/wiki/Audio) |<em>Optional</em>. Message is an audio file, information about the file |
| document | [Document](https://github.com/xSklero/python-telegram-api/wiki/Document) |<em>Optional</em>. Message is a general file, information about the file |
| photo |Array of [PhotoSize](https://github.com/xSklero/python-telegram-api/wiki/PhotoSize) |<em>Optional</em>. Message is a photo, available sizes of the photo |
| sticker | [Sticker](https://github.com/xSklero/python-telegram-api/wiki/Sticker) |<em>Optional</em>. Message is a sticker, information about the sticker |
| video | [Video](https://github.com/xSklero/python-telegram-api/wiki/Video) |<em>Optional</em>. Message is a video, information about the video |
| video_note | [VideoNote](https://github.com/xSklero/python-telegram-api/wiki/VideoNote) |<em>Optional</em>. Message is a <a href="https://telegram.org/blog/video-messages-and-telescope">video note</a>, information about the video message |
| voice | [Voice](https://github.com/xSklero/python-telegram-api/wiki/Voice) |<em>Optional</em>. Message is a voice message, information about the file |
| caption |String |<em>Optional</em>. Caption for the animation, audio, document, photo, video or voice, 0-1024 characters |
| caption_entities |Array of [MessageEntity](https://github.com/xSklero/python-telegram-api/wiki/MessageEntity) |<em>Optional</em>. For messages with a caption, special entities like usernames, URLs, bot commands, etc. that appear in the caption |
| contact | [Contact](https://github.com/xSklero/python-telegram-api/wiki/Contact) |<em>Optional</em>. Message is a shared contact, information about the contact |
| dice | [Dice](https://github.com/xSklero/python-telegram-api/wiki/Dice) |<em>Optional</em>. Message is a dice with random value |
| game | [Game](https://github.com/xSklero/python-telegram-api/wiki/Game) |<em>Optional</em>. Message is a game, information about the game. |
| poll | [Poll](https://github.com/xSklero/python-telegram-api/wiki/Poll) |<em>Optional</em>. Message is a native poll, information about the poll |
| venue | [Venue](https://github.com/xSklero/python-telegram-api/wiki/Venue) |<em>Optional</em>. Message is a venue, information about the venue. For backward compatibility, when this field is set, the <em>location</em> field will also be set |
| location | [Location](https://github.com/xSklero/python-telegram-api/wiki/Location) |<em>Optional</em>. Message is a shared location, information about the location |
| new_chat_members |Array of [User](https://github.com/xSklero/python-telegram-api/wiki/User) |<em>Optional</em>. New members that were added to the group or supergroup and information about them (the bot itself may be one of these members) |
| left_chat_member | [User](https://github.com/xSklero/python-telegram-api/wiki/User) |<em>Optional</em>. A member was removed from the group, information about them (this member may be the bot itself) |
| new_chat_title |String |<em>Optional</em>. A chat title was changed to this value |
| new_chat_photo |Array of [PhotoSize](https://github.com/xSklero/python-telegram-api/wiki/PhotoSize) |<em>Optional</em>. A chat photo was change to this value |
| delete_chat_photo |True |<em>Optional</em>. Service message: the chat photo was deleted |
| group_chat_created |True |<em>Optional</em>. Service message: the group has been created |
| supergroup_chat_created |True |<em>Optional</em>. Service message: the supergroup has been created. This field can't be received in a message coming through updates, because bot can't be a member of a supergroup when it is created. It can only be found in reply_to_message if someone replies to a very first message in a directly created supergroup. |
| channel_chat_created |True |<em>Optional</em>. Service message: the channel has been created. This field can't be received in a message coming through updates, because bot can't be a member of a channel when it is created. It can only be found in reply_to_message if someone replies to a very first message in a channel. |
| migrate_to_chat_id |Integer |<em>Optional</em>. The group has been migrated to a supergroup with the specified identifier. This number may be greater than 32 bits and some programming languages may have difficulty/silent defects in interpreting it. But it is smaller than 52 bits, so a signed 64 bit integer or double-precision float type are safe for storing this identifier. |
| migrate_from_chat_id |Integer |<em>Optional</em>. The supergroup has been migrated from a group with the specified identifier. This number may be greater than 32 bits and some programming languages may have difficulty/silent defects in interpreting it. But it is smaller than 52 bits, so a signed 64 bit integer or double-precision float type are safe for storing this identifier. |
| pinned_message | [Message](https://github.com/xSklero/python-telegram-api/wiki/Message) |<em>Optional</em>. Specified message was pinned. Note that the Message object in this field will not contain further <em>reply_to_message</em> fields even if it is itself a reply. |
| invoice | [Invoice](https://github.com/xSklero/python-telegram-api/wiki/Invoice) |<em>Optional</em>. Message is an invoice for a [Payment](https://github.com/xSklero/python-telegram-api/wiki/Payment), information about the invoice. |
| successful_payment | [SuccessfulPayment](https://github.com/xSklero/python-telegram-api/wiki/SuccessfulPayment) |<em>Optional</em>. Message is a service message about a successful payment, information about the payment. |
| connected_website |String |<em>Optional</em>. The domain name of the website on which the user has logged in. <a href="/widgets/login">More about Telegram Login »</a> |
| passport_data | [PassportData](https://github.com/xSklero/python-telegram-api/wiki/PassportData) |<em>Optional</em>. Telegram Passport data |
| proximity_alert_triggered | [ProximityAlertTriggered](https://github.com/xSklero/python-telegram-api/wiki/ProximityAlertTriggered) |<em>Optional</em>. Service message. A user in the chat triggered another user's proximity alert while sharing Live Location. |
| reply_markup | [InlineKeyboardMarkup](https://github.com/xSklero/python-telegram-api/wiki/InlineKeyboardMarkup) |<em>Optional</em>. Inline keyboard attached to the message. <code>login_url</code> buttons are represented as ordinary <code>url</code> buttons. |