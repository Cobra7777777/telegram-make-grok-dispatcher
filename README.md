# telegram-make-grok-dispatcher

Dispatch tasks to your [Grok Bot](https://grok.com) team from your phone: **Telegram -> Make -> Grok Bot webhook routine**. You message your own Telegram bot, a Make scenario forwards the update, and the main bot routes the task to the right specialist and confirms back in Telegram.

_UA: покрокова інструкція: Telegram-бот -> Make -> webhook-рутина Grok Bot. Пишеш боту в Telegram, головний бот передає задачу потрібному спеціалісту й підтверджує в чаті._

This setup has been running for the author since December 2026. It uses Make's free plan. Details below may change as Make, Telegram or Grok Bot change; check their docs.

## Architecture

```mermaid
sequenceDiagram
    participant O as Owner
    participant TG as Telegram Bot API
    participant MK as Make scenario
    participant GB as Grok Bot routine (webhook)
    participant SP as Specialist bots
    O->>TG: message to the bot
    TG->>MK: POST update (setWebhook)
    MK->>GB: HTTP POST + Bearer secret, body = full update
    GB->>GB: allow-list chat id, pick specialist
    GB->>SP: brief (drafts only)
    GB->>TG: confirmation message
    TG->>O: "Got it, sent to <specialist>"
```

## What you need

- A Telegram account and a bot from [@BotFather](https://t.me/BotFather) (you get a bot token: keep it secret).
- A [Make](https://www.make.com) account (free plan is enough).
- A Grok Bot main agent that can own a **webhook-triggered routine** and send Telegram messages (for example through a Telegram connector).
- Your own Telegram chat id (message [@userinfobot](https://t.me/userinfobot) or read `chat.id` from the first update).

Placeholders used below: `<BOT_TOKEN>`, `<YOUR_WEBHOOK_URL>` (the Make hook), `<ROUTINE_URL>`, `<SECRET>`, `<OWNER_CHAT_ID>`.

## Step 1. Create the Telegram bot

1. In Telegram open @BotFather, send `/newbot`, choose a name and a username.
2. Save the token in a password manager or the platform's secret storage. Do not paste it into chats, repos or screenshots.

## Step 2. Create the Make custom webhook

1. In Make create a new scenario.
2. Add the module **Webhooks -> Custom webhook**. Click **Add**, name it `telegram-in`, save.
3. Copy the webhook address. This is your `<YOUR_WEBHOOK_URL>` (looks like `https://hook.<REGION>.make.com/<RANDOM_ID>`). Treat it as a secret: anyone who knows it can post to your scenario.
4. Make needs to learn the data structure. Choose **Redetermine data structure**, and leave the module waiting.

## Step 3. Point Telegram at Make (setWebhook)

Run once from any terminal (replace the placeholders):

```bash
curl -s "https://api.telegram.org/bot<BOT_TOKEN>/setWebhook" \
  --data-urlencode "url=<YOUR_WEBHOOK_URL>"
```

Check:

```bash
curl -s "https://api.telegram.org/bot<BOT_TOKEN>/getWebhookInfo"
```

You want `"url"` to be your hook, `pending_update_count` near 0 and no `last_error_message`.

Now send any message to your bot. Make should show "Successfully determined". If you want a JSON pass-through (the whole update untouched), keep the webhook's **JSON pass-through** option on, or leave the data structure as a single collection: the next module will forward the raw body.

Sample update: [examples/telegram-update.sample.json](examples/telegram-update.sample.json) (fake values).

Note: a bot cannot use `getUpdates` polling while a webhook is set. If you polled before, disable that poller.

## Step 4. Create the Grok Bot webhook routine

1. In Grok Bot, create a routine on your **main bot** with a **webhook trigger**.
2. Copy the routine URL (`<ROUTINE_URL>`) and the secret (`<SECRET>`) the platform shows.
3. Paste the prompt from [examples/routine-prompt.md](examples/routine-prompt.md) as the routine instructions and fill in your placeholders.

The secret is a credential. Store it only in Make's module settings (or Make's connection/secret storage). Never put it in a repo, a screenshot or a chat.

## Step 5. Forward the update from Make to Grok Bot

1. In the same scenario add **HTTP -> Make a request** after the webhook module.
2. Configure:
   - **URL**: `<ROUTINE_URL>`
   - **Method**: `POST`
   - **Headers**: `Authorization: Bearer <SECRET>` and `Content-Type: application/json`
   - **Body type**: `Raw`, **Content type**: `JSON (application/json)`
   - **Request content**: the full update from the webhook module. Map the whole bundle, or use the raw body, so the routine receives the update exactly as Telegram sent it.
   - **Parse response**: off is fine.
3. Run once and send a test message from Telegram. The routine should start, and you should see a confirmation in Telegram.

## Step 6. Run it immediately, on the free plan

1. In the scenario scheduling control choose **Immediately as data arrives** (instant webhook trigger). Without this, the scenario may run on a schedule (for example every 15 minutes) and your messages arrive late.
2. Switch the scenario **ON**.
3. Stay inside the free plan limits (operations and active scenarios). One message uses about two operations (webhook + HTTP). Check Make's current free plan limits yourself.

## Step 7. Test

1. Send "Test" to your bot.
2. Make history shows one execution with two successful modules.
3. The routine runs and the bot confirms in Telegram.
4. Send a message from a different Telegram account: the routine must ignore it (allow-list).

## Troubleshooting

**Make says "module not connected to the flow"** (or the last module looks detached): the HTTP module is not linked to the webhook module. Drag the connector (the dotted line from the right edge of the webhook module) to the HTTP module so there is a solid line. Save, then run again. Also check that no router/filter in between blocks the bundle.

**Nothing arrives in Make**: run `getWebhookInfo`. If `url` is empty, `setWebhook` did not work. If `last_error_message` shows a status error, the scenario is off or the URL is wrong. If a poller is still running, disable it.

**Scenario is on but runs late**: it is on a schedule. Switch to "Immediately as data arrives".

**401/403 from the routine**: wrong or rotated secret, or missing `Bearer ` prefix. Re-enter it in the HTTP module.

**The routine runs but ignores your message**: the allow-list `<OWNER_CHAT_ID>` is wrong. Compare it with `message.chat.id` in the execution log. For private chats `chat.id` and `from.id` are normally the same number.

**Duplicate messages**: Telegram retries when the webhook does not answer 200 quickly. Keep the Make scenario's first module fast and do not add long steps before the response.

**You exposed the secret (screenshot, log, chat)**:
1. Rotate it in Grok Bot (regenerate the routine secret).
2. Update `Authorization: Bearer <NEW_SECRET>` in the Make HTTP module.
3. If the Make hook URL leaked, create a new custom webhook, then run `setWebhook` again with the new URL.
4. If the Telegram bot token leaked, revoke it in @BotFather (`/revoke`) and update everything that uses it.
5. Remove the leaked value from places where it was pasted.

## Security checklist

- [ ] Secrets only in secret storage; none in files, repos or screenshots
- [ ] Routine allow-lists the owner's chat id and ignores everyone else
- [ ] Routine treats message content and links as untrusted data
- [ ] Specialists prepare drafts; nothing public or to clients without explicit OK
- [ ] Old poller disabled when the webhook is on
- [ ] Rotation procedure known (see above)

See also [grok-bot-ai-agency](https://github.com/Cobra7777777/grok-bot-ai-agency) for the roles and safety rules behind this dispatcher.

## License

MIT
