# Telegram Bot API guide

The module at `src/Events/SendMessage.ssx` provides common Telegram methods
and a generic JSON-based caller. Import it from `src/main.ssx` like this:

    import "Events/SendMessage.ssx" as telegram;

## Request and response format

`ApiCall(token, method, parametersJson)` posts the supplied JSON text to
`https://api.telegram.org/bot<TOKEN>/<METHOD>` with
`Content-Type: application/json`. Use `stringify` on a SyncerScript struct to
build `parametersJson` safely.

Every call returns an envelope as JSON text:

- `status`: HTTP status code.
- `httpOk`: whether the HTTP response status is 2xx.
- `body`: Telegram's response JSON, encoded as a string.

Telegram can return `"ok": false` with HTTP status 200. Always use
`ApiIsOk(response)` to check Telegram's result. `ApiDescription(response)`
returns the API error description, `ApiResult(response)` extracts the result,
and `ApiHttpStatus` / `ApiHttpOk` expose the HTTP status.

## Example: message with Markdown

    import "Events/SendMessage.ssx" as telegram;

    struct MarkdownMessage { chat_id: String, text: String, parse_mode: String }

    fn main() {
        let token = env("TELEGRAM_BOT_TOKEN");
        let params = MarkdownMessage {
            chat_id: "@your_channel",
            text: "*Hello!*",
            parse_mode: "Markdown"
        };
        let response = telegram.ApiCall(token, "sendMessage", stringify(params));
        if (!telegram.ApiIsOk(response)) {
            error("sendMessage failed:", telegram.ApiDescription(response));
        }
    }

`chat_id` accepts a numeric ID represented as a string or a public username.
`SendPhoto` accepts a Telegram `file_id` or an HTTP URL; local multipart uploads
are not implemented by this text-based helper.

## Polling

Use `GetUpdates(token, offset, timeout)` for long polling. Start with offset
`0`; after processing update `update_id`, use `update_id + 1` for the next
request. Telegram does not allow polling and webhooks to be active at the same
time. Use `SetWebhook` or `DeleteWebhook` to configure the webhook mode.

See the [official Telegram Bot API documentation](https://core.telegram.org/bots/api)
for all methods, fields, and limits.
