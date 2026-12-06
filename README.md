# SSX Gram Telegram Bot API

A small Telegram Bot API library written in SyncerScript. It uses SyncerScript's
built-in synchronous HTTPS `fetch` function and sends JSON requests.

## Use the library

Import the API module from a script under `src/`:

    import "Events/SendMessage.ssx" as telegram;

    fn main() {
        let token = env("TELEGRAM_BOT_TOKEN");
        let response = telegram.SendMessage(token, "@your_channel", "Hello from SSX Gram!");
        if (telegram.ApiIsOk(response)) {
            print("Message sent:", telegram.ApiResult(response));
        } else {
            error("Telegram error:", telegram.ApiDescription(response));
        }
    }

The runnable [send-message example](examples/send_message.ssx) reads
`TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` from the environment:

    ssx run examples/send_message.ssx

Set both variables before running it; do not put bot tokens in source control.

## Available methods

- `GetMe(token)`
- `GetUpdates(token, offset, timeout)`
- `SendMessage(token, chatId, text)`
- `SendPhoto(token, chatId, photoUrlOrFileId, caption)`
- `EditMessageText(token, chatId, messageId, text)`
- `AnswerCallbackQuery(token, callbackQueryId, text)`
- `SetWebhook(token, url)`
- `DeleteWebhook(token)`
- `ApiCall(token, method, parametersJson)` for any Bot API method

Calls return JSON text with `status`, `httpOk`, and `body` fields. `body` is
Telegram's raw JSON response encoded as a string. Check `ApiIsOk(response)` for
Telegram's API result; an API error may still have an HTTP 200 status. Use
`ApiHttpStatus`, `ApiHttpOk`, `ApiDescription`, and `ApiResult` to inspect it.

For optional parameters such as `parse_mode` or `reply_markup`, define a
SyncerScript `struct`, serialize it with `stringify`, and pass it to
`ApiCall`. See [the API guide](docs/telegram-bot-api.md).
