# Aakash Ki Opinion

Telegram landing page based on the B2 Express design, with per-click Telegram invite links, Redis attribution storage, Telegram join-request webhook, and Meta Conversions API Subscribe events.

## Vercel environment variables

Configure these in the Aakash Ki Opinion Vercel project (Production, and Preview if needed):

- `TELEGRAM_BOT_TOKEN` — Telegram bot token.
- `TELEGRAM_CHAT_ID` — destination Telegram channel/group ID for Aakash Ki Opinion. The bot must be an administrator and have permission to create invite links and manage join requests.
- `KV_REST_API_URL` — Redis REST endpoint.
- `KV_REST_API_TOKEN` — Redis REST token. Use a database dedicated to this project, or unique keys.
- `META_PIXEL_ID` — `1175372348405287`.
- `META_CAPI_ACCESS_TOKEN` — access token for this same Meta Pixel.
- `WEBHOOK_SETUP_SECRET` — a long random secret used to protect webhook setup.
- Optional: `APP_BASE_URL` — deployed site base URL, e.g. `https://your-domain.vercel.app`. If omitted, webhook setup uses the incoming host.
- Optional: `META_GRAPH_API_VERSION` (defaults to `v24.0`), `META_TEST_EVENT_CODE` (only while testing).

Do not reuse the B2 Express channel ID or its Redis database. Do not expose tokens in frontend code or commit them to GitHub.

## Deploy and configure

1. Import this repository into Vercel and deploy the `main` branch.
2. Add the environment variables above and redeploy.
3. Make the Telegram bot an administrator in the Aakash Ki Opinion channel and grant invite-link and join-request permissions.
4. Configure the Telegram webhook by POSTing to `/api/setup-webhook` with header `x-setup-secret: <WEBHOOK_SETUP_SECRET>`.
5. Visit the landing page with UTM parameters or `fbclid`, click Join, and submit a Telegram join request. Confirm Vercel logs show `Telegram join request saved` and, when Meta succeeds, `Meta CAPI Subscribe sent`.
6. Check Meta Events Manager Test Events using `META_TEST_EVENT_CODE` during testing, then remove that variable for normal reporting.

## Tracking flow

Landing PageView → click Join → `/api/create-invite` creates a unique Telegram join-request link and saves attribution in Redis → Telegram sends `chat_join_request` to `/api/telegram` → subscriber is saved in Redis → Meta CAPI Subscribe is attempted.

Subscribe is sent on a tracked Telegram channel/group join request, not merely on a button click.
