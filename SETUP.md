# News Bot — Setup (about 20 minutes, no coding)

**What you get:** a Telegram digest of top AI/LLM and Ecommerce items every day at 9:00 AM IST, 🚨 alerts for major news (checked every 6 hours), and 👍/👎 buttons on every item that tune future ranking.

## 1. Create the Telegram bot
1. In Telegram, open **@BotFather** → send `/newbot` → follow the prompts. Copy the **token** it gives you. Treat it like a password.
2. Open your new bot and press **Start**, then send it any message (e.g. "hi").
3. Get your chat ID: in a browser open `https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates` (replace `<YOUR_TOKEN>`). Find `"chat":{"id": 123456789` — that number is your **chat ID**. Do this *before* the first bot run.

## 2. Get a free Gemini API key
1. Go to **aistudio.google.com/apikey** and sign in with a Google account (a personal account is simplest; check your company's policy if you use a work one).
2. Click **Create API key** (let it create a new project if asked) and copy the key. Do not enable billing, so it stays free.
3. Optional: in Google AI Studio, check the **Rate limits** page to see your free daily quota for `gemini-3.5-flash-lite`.

## 3. Create the GitHub repo
1. Create a free GitHub account → **New repository** → name it `news-bot` → set it **Private** (it will store your reading history and votes).
2. Upload everything from this folder: **Add file → Upload files**.
   - macOS hides the `.github` folder: press `Cmd + Shift + .` in Finder to show it.
   - If the upload skips it, use **Add file → Create new file**, type the name `.github/workflows/news-bot.yml`, and paste in the file's contents.
3. Confirm the repo contains: `bot.py`, `feeds.yaml`, `profile.md`, `requirements.txt`, `.github/workflows/news-bot.yml`. (The `state/` folder is created automatically on the first run.)

## 4. Add your secrets (never put these in files or chats)
Repo → **Settings → Secrets and variables → Actions → New repository secret**. Add three:

| Name | Value |
|---|---|
| `GEMINI_API_KEY` | your Gemini API key |
| `TELEGRAM_BOT_TOKEN` | the BotFather token |
| `TELEGRAM_CHAT_ID` | your chat ID number |

Then **Settings → Actions → General → Workflow permissions → Read and write permissions → Save**.

## 5. Test it
Repo → **Actions** tab → **News Bot** → **Run workflow** → mode `digest` → Run. After 1–3 minutes the digest should appear in Telegram. If not, open the run and read the log (lines starting with `[warn]` explain why).

From then on it runs by itself. GitHub may delay scheduled runs by 5–30 minutes, so expect the digest around 9:00–9:30 AM IST.

## How the 👍/👎 learning works
- Tap 👍/👎 under any item. Your vote is picked up at the next run (within ~6 hours); the button then shows ✓. You can change your vote.
- The bot learns per **source** and per **topic** (recent votes count more; the influence fades with a 30-day half-life), and shows the AI model your recently liked/disliked titles when scoring. Expect a visible effect after roughly 20–30 votes.
- Votes only nudge scores; the bot never fully mutes a source.

## Customising
- **Interests:** edit `profile.md` in plain English.
- **Sources / digest size / alert strictness:** edit `feeds.yaml` (`digest_size`, `alert_threshold`, add or remove feeds).
- **Too many alerts?** Raise `alert_threshold` to 9.5. **Too few?** Lower to 8.5.
- **Different Gemini model:** repo **Settings → Secrets and variables → Actions → Variables** → add `GEMINI_MODEL` (e.g. `gemini-3.8-flash`). By default the bot tries `gemini-3.5-flash-lite`, then `gemini-3.1-flash-lite`.

## Cost and safety notes
- Everything is free: GitHub Actions, Telegram, and the Gemini free tier. The bot makes only a handful of AI calls per day (30 items per call). If the free quota runs out, the bot simply retries on the next run; nothing is lost, but items may arrive late. Free limits can change, so check AI Studio's rate-limits page.
- Free-tier data may be used by Google to improve its products (see Google's Gemini API terms). Only public article titles and short excerpts go to Gemini, never secrets. Don't put confidential company information in `profile.md`.
- Fetched articles are treated as data, not instructions.
- If a token ever leaks, revoke it (BotFather `/revoke`, or delete the API key in the Console) and update the GitHub secret.
- Some sources (notably Reddit) sometimes block cloud IPs; the bot just skips them.
