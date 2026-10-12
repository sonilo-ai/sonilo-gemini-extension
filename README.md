# Sonilo for Gemini CLI and Antigravity

Generate commercially licensed music, sound effects, newly mixed videos,
translated subtitles, and dubbed videos from text, a video URL, or a local
file, directly in Gemini CLI or Google Antigravity — powered by Sonilo's
hosted generation service.

This one repository is both a Gemini CLI extension (`gemini-extension.json`)
and an Antigravity plugin (`plugin.json` + `mcp_config.json`). Both use the
same hosted MCP server and the same skill.

> Status: not yet published. It is not listed in the
> [Gemini CLI extensions gallery](https://geminicli.com/extensions/) or the
> Antigravity marketplace yet; install it from this repository.

## Requirements

- A **Sonilo Platform** account at
  [platform.sonilo.com](https://platform.sonilo.com/sign-up) — this is the
  developer/API account you sign in with during authorization. It is separate
  from a consumer `sonilo.com` account; if you only have the latter, create a
  Platform account first.
- [Gemini CLI](https://geminicli.com/docs/) or the
  [Antigravity CLI](https://antigravity.google/docs/getting-started) (`agy`).

No API key is configured here. Access is per-user via OAuth — you
sign in with your Sonilo Platform account, no key to copy or paste.

## Install

### Antigravity

```bash
agy plugin install https://github.com/sonilo-ai/sonilo-gemini-extension
```

### Gemini CLI

```bash
gemini extensions install https://github.com/sonilo-ai/sonilo-gemini-extension
```

### Local development installation

```bash
git clone https://github.com/sonilo-ai/sonilo-gemini-extension.git
agy plugin install ./sonilo-gemini-extension        # Antigravity
gemini extensions link ./sonilo-gemini-extension    # Gemini CLI
```

`agy plugin validate` and `gemini extensions validate` check the manifests;
`agy plugin list` and `gemini extensions list` show what was loaded.

## Authorize

You sign in to your [Sonilo Platform](https://platform.sonilo.com) account in
the browser and approve access. The CLI stores the resulting token locally per
user; this package ships no key, secret, or token.

- **Antigravity:** open `/mcp`, select `sonilo_sonilo-platform`, and choose
  **Authenticate**. After you approve, the browser shows a code; paste it back
  into the CLI.
- **Gemini CLI:** run `/mcp auth sonilo-platform`. Sign-in needs a browser on
  the same machine, so it does not work in a headless or remote SSH session.

Repeat the same step anytime to refresh the connection; `/mcp` shows its
status.

The bundled connection is named `sonilo-platform` so an existing local Python
MCP named `sonilo` cannot override it. Antigravity prefixes it with the plugin
name, which is why it appears there as `sonilo_sonilo-platform`.

## Capabilities

- Create music from a text prompt
- Match music to the pacing and edits of a video
- Generate sound effects from text or a video
- Return a new video with generated music while optionally preserving speech
- Return a new video with generated sound effects mixed in
- Generate music and sound effects together in one soundtrack or new video
- Generate multiple music versions and separate instrument stems
- Place sound effects at specified times
- Duck music under voice audio
- Review translated subtitles before dubbing into the requested languages
- Use an eligible account's 15-second dubbing preview, then request a full video
- Inspect current USD cash balance, account services, trial allowance, and historical usage
- Retrieve an existing generation after waiting or a timeout without resubmission

Features depend on the connected hosted tool schemas and account access.

### Local files

Sonilo's tools take media as URLs. For a file on your machine, the agent asks
the service for a one-time upload URL (`create_upload_url`), sends the file
with `curl -T`, and passes the resulting link to the tool you asked for.
Videos, audio, and `.srt`/`.vtt` subtitles are accepted, up to your account's
upload limit. Uploads are temporary working files, not storage. The agent
uploads only the file you asked it to process.

### Example prompts

- "Create 30 seconds of upbeat lo-fi music for a product demo."
- "Create a cinematic 3-second whoosh sound effect."
- "Add cinematic music to `./cuts/launch.mp4` and give me a new video, keeping the speech."
- "Give me three music choices for this 30-second café ad: `<video URL>`"
- "Generate 30 seconds of jazz with separate drums and bass tracks."
- "Translate `./ep1.mp4` into English subtitles first. I will correct the product names before dubbing."
- "Let me try English dubbing for free: `<video URL>`"
- "What is my cash balance, and how many free text-to-music runs remain?"

Media URLs must be public HTTPS links. The agent returns actual result
links for previews, subtitles, videos, variants, and stems.

## Billing

Generation, transcription, dubbing, and video-analysis tools can consume
existing account credits. Available free runs depend on the service and
account; dubbing previews require one target language and no supplied script.
Multiple music variants and multi-language dubbing can cost more. Account,
task, and upload tools (`get_account_services`, `get_usage`,
`get_generation_task`, `create_upload_url`) never incur a charge. Paid tools
run only after you explicitly ask for them.

## What this connects to

On either host, this adds a single **remote MCP server** and one skill:

- **Endpoint:** `https://api.sonilo.com/mcp` (HTTPS, Streamable HTTP MCP)
- **Authorization server:** Sonilo's Clerk instance at
  `clerk.platform.sonilo.com` (OAuth 2.1 + PKCE; the client registers
  dynamically — no pre-shared client secret)
- **Uploads:** a local file you ask the agent to process is sent with an HTTP
  PUT to the presigned URL returned by `create_upload_url`
- **Data sent:** your prompts, any media URLs you provide, and any local file
  you ask to have processed
- **Data stored:** the OAuth token, kept locally per user by the CLI

It ships no hooks, commands, sub-agents, rules, policies, or binaries, and
reads no environment variables or local credentials.

## Support

- Platform / account: [platform.sonilo.com](https://platform.sonilo.com)
- Website: [sonilo.com](https://sonilo.com)
- Contact: info@sonilo.com

## Release verification

Run the structural checks locally:

```bash
python3 scripts/check_release.py
```

Include production endpoint, OAuth metadata, and public-link checks:

```bash
python3 scripts/check_release.py --live
```

## License

MIT — see [LICENSE](LICENSE).
