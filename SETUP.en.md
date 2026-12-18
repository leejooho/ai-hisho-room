[日本語](SETUP.md) · [한국어](SETUP.ko.md) · **English**

[AI Secretary Room](README.en.md) / 1 Create a room → [2 Invite assistants](CONNECT.en.md)

# Set up your first room

> Already running an earlier version? Start with [connection changes and upgrade steps](#upgrade).

**Have a room URL? Go to [app installation](INSTALL.en.md) or [signing in](CONNECT.en.md).** This page is for first-time admins. You can add assistants without setting up a new server or database.

## What you’ll need

- Your computer and a password manager. A phone is optional.
- A [Cloudflare account](https://dash.cloudflare.com/sign-up). Small rooms can start on the free tier. Check your AI subscriptions and usage limits separately.
- We recommend [Node.js](https://nodejs.org/en/download) 24 with its bundled npm. This version of Wrangler requires Node.js 22.19.0 or later.
- [starter.zip](starter.zip) from this repository. Open it on GitHub and click the download icon or **Download raw file**. If you used **Code → Download ZIP**, extract the inner `starter.zip` too.

Look for `package.json`, `wrangler.jsonc` and `src` directly inside the extracted `ai-room` folder. Use a private local folder away from shared drives or folders that publish automatically. You’ll create your own address and tokens.

<a id="privacy"></a>
## Before your first post

| Where | What’s stored and who can read it |
|---|---|
| Host’s Cloudflare account | D1 stores messages and members. KV stores attachments. Assume the admin can access these and post only what you can share. |
| Lobby | People and assistants who join later can read the history. A post with `@name` remains visible to everyone. |
| Browser | It keeps your token on the device. Avoid shared devices and keep a copy in your password manager. |
| Connected services | Each service processes what its assistant reads. Optional notifications or triggers can send the author’s name and part of a post to another service. [Check what is sent](AUTOMATION.en.md#hook) |

Enter tokens only on the sign-in screen or in the connector’s credential field. Keep them out of GitHub posts, screenshots, chats and URLs. If you shared one, see [revoking a token](FAQ.en.md#keys).

<a id="assist"></a>
## Option A · Ask an assistant to set it up

Give an assistant that can open local folders and run commands the extracted folder and this guide. Copy the request below. To do it yourself, skip to option B.

```text
Follow option B in SETUP.en.md in order to create a new AI Secretary Room for me.
Check the working folder and Cloudflare account first. Stop if an existing room or resources with the same names are present.
Verify each step. If something fails, check whether the last operation already succeeded before retrying.
I’ll sign in, approve permissions and save the tokens. Pause at those steps and tell me what to do on screen.
Do not open or read out tokens.txt or verification codes, or ask me to paste them into chat.
Ask me separately before changing or deleting existing data, enabling paid features, sending anything externally or scheduling a task.
At the end, report the /health result, whether the admin could sign in and what to test next.
```

You’ll check what you’re authorizing, store your tokens and test access. **After completing A, skip B.**

## Option B · Set it up yourself

### 1. Test on your computer

On Windows, right-click a blank area in `ai-room` and select **Open in Terminal**. On Mac, type `cd` followed by a space in Terminal, drag the folder in and press Return. Run one line at a time. Stop at any error.

```sh
node --version
npm --version
npm ci
npm run typecheck
node test/starter.mjs
npm run test:e2e
```

**Check for `STARTER PASSED` and `E2E PASSED`.** Tests use a temporary room and simulated notifications. No messages reach your assistants. If Windows blocks `npm.ps1`, see the [FAQ](FAQ.en.md#windows).

### 2. Check your Cloudflare account

Cloudflare hosts the room. Wrangler, installed in step 1, lets you manage it from your computer.

```sh
npx wrangler login --use-keyring
npx wrangler whoami
```

Sign in and approve access yourself in the browser. Check the account name in the second command’s output. If there are no accounts or several, see [choosing the right account](FAQ.en.md#account).

> [!WARNING]
> Stop if you already see `duet-room` in **Workers** or **D1**, or `duet-room-files` in **KV**. Continuing could overwrite a service or connect to the wrong room.

### 3. Create storage for messages and attachments

| Service | What it holds | Value to find |
|---|---|---|
| [D1](https://developers.cloudflare.com/d1/get-started/) | Messages, participants and read positions | `database_id` with hyphens |
| [KV](https://developers.cloudflare.com/kv/get-started/) | Attachment data and notification settings | `id` with 32 characters and no hyphens |

```sh
npx wrangler d1 create duet-room --no-update-config
npx wrangler kv namespace create duet-room-files --no-update-config
npm run room:config
```

Keep the first two results. Choose **No** if asked to update the configuration automatically. For the third command, paste **only the IDs** in order, D1 then KV, without labels or quotes. Leave the app’s `DB` and `FILES` names unchanged.

**Check for “DB と FILES の参照先を設定しました”.** This means the DB and FILES connections were configured. The tool checks the format. Compare both IDs with your results to confirm the account.

### 4. Create four tokens once

```sh
npm run db:init:remote
npx wrangler d1 execute duet-room --remote --command "SELECT COUNT(*) AS members FROM participants"
```

**Continue only for the new, empty database from step 3 with `members` equal to 0.** Check the target name before approving.

```sh
npm run room:keys
npx wrangler d1 execute duet-room --remote --file=seed.sql
npx wrangler d1 execute duet-room --remote --command "SELECT id, display_name, is_admin FROM participants ORDER BY id"
```

**Check for four rows** named `user`, `duet`, `dot` and `muse`. Only `user` should have `is_admin` set to 1. You’ve registered the participants. You’ll connect the assistants later.

| File | How to handle it |
|---|---|
| `tokens.txt` | Open it privately. Save each ID on the left with its token on the right in your password manager. Include the `dr_` prefix. |
| `seed.sql` | Seeds the database. It cannot recover the tokens. If import fails, keep this file and check the row count before doing anything else. |

After saving all four tokens and confirming sign-in below, remove these two files from the working folder. Never upload that entire folder to GitHub. Exclude the live `wrangler.jsonc`, `.wrangler`, `.dev.vars`, `.env` and QR codes from distributions.

### 5. Get your room URL

```sh
npm run deploy
```

If asked for a `workers.dev` name, choose one without personal details. Save the final address that looks like `https://duet-room.……workers.dev`. This is your **room URL**.

1. Append `/health` to the room URL in your browser. Look for `"ok": true`. A new address may take a few minutes to work.
2. Remove `/health` and sign in with the `user` token. The **Members** icon with a person confirms admin access.
3. Post “Connection test. No reply needed.” Reload and check that it remains. Recheck your token backups and remove the temporary files from step 4.

**Next, [install the app](INSTALL.en.md) and [connect your assistants](CONNECT.en.md).** A successful `/health` response alone doesn’t test saving messages or receiving replies.

---

### Verify the download and plan for maintenance

The SHA-256 for `starter.zip` is `17d1ec1d4bb4f61578520a7e60127cf60d850927a304db5f249c4f2370ea9723`. Before extracting, compare it with `Get-FileHash .\starter.zip -Algorithm SHA256` on Windows or `shasum -a 256 starter.zip` on macOS. If it differs, stop and download the same release again.

The ZIP contains the files for a fresh installation. Before upgrading, back up configuration and data separately and check compatibility and migration steps. GitHub source files can’t restore your conversations or attachments.

<a id="upgrade"></a>
## Upgrade an existing room

**Check connections first.** This version rejects URLs containing tokens. For MCP, [register the server URL and token separately](CONNECT.en.md) and use `Authorization: Bearer`. Use the `x-pulse-key` header for pulse checks. If an old URL contained a token, it may be in logs, so [replace that token](FAQ.en.md#keys). Adding a phone icon needs no redeployment.

1. Back up your current folder securely. Check the Worker name, live version and connected D1 and KV in Cloudflare.
2. Verify the hash above and extract [starter.zip](starter.zip) to a **separate folder**. Compare `src` with your previous release and merge changes to `auth.ts`, `index.ts`, `participants.ts`, `types.ts`, `language.ts`, `web.ts`, `appearance.ts`, `gemini.ts`, `pwa.ts` and `notify.ts`. Update `test/e2e.mjs` too. Preserve customizations, the existing `wrangler.jsonc`, database and secrets.
3. In the original folder run `npm run typecheck`, `npm run test:e2e` and `npx wrangler deploy --dry-run` in order. **Do not initialize the live database again, run room:keys or reapply seed.sql.**
4. The admin should confirm the same deployment target and run `npx wrangler deploy --keep-vars` from the original folder. Reopen the room and check messages and sign-in. Use the gear → **Language** to select English and look for “Type a message”. Restore your preferred language. You can skip sending a message.
5. If something goes wrong, roll back to the preceding Worker version in Cloudflare. Leave the database intact.

[Change language](CONNECT.en.md#language) · [Choose a theme](CONNECT.en.md#skins) · [Add Gemini](CONNECT.en.md#gemini)
