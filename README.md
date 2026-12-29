# hai-guardian

Runtime governance for coding agents. Scores every prompt and tool call against
your organisation's policy and blocks what crosses the threshold, in the agent,
before the model sees it.

> This file is generated. It is synced from `dist-docs/marketplace-README.md` in
> `holistic-ai/hai-guardian` on every release. Edits made here are overwritten.

## Install

### Prerequisites

> While the plugin is in private beta, access is restricted to the `holistic-ai`
> GitHub organization. Once public, steps 1 and 2 will not be required.

1. **GitHub access**: membership of the `holistic-ai` organization.
2. **GitHub CLI**, for authentication: `brew install gh && gh auth login`.
3. **A platform account**, with an asset created, on your Holistic AI console.

No Node.js and no Python. The plugin ships a native binary per platform behind a
POSIX `sh` shim, because `bash` and `node` are not present on every host.

### Get your three values

Open your asset in the console, go to **Monitoring → Connect**, and copy all
three from that page rather than assembling them by hand:

| Value | What it is |
|---|---|
| `holistic_url` | The platform **API** host, e.g. `https://api.<stage>.app.holisticai.io` |
| `holistic_token` | The API key, from the **Keys** tab. Revocable there. |
| `holistic_asset_id` | The asset incidents are attributed to |

`holistic_url` is the API host, **not** the console you sign in to. They are
different distributions and the console rejects non-browser clients at the edge,
so pointing the plugin at it fails in a way that looks like a bad key.

### Codex, Antigravity and Cursor

These hosts have no per-plugin settings, so the three values go in a file the
plugin reads directly. Create it once per machine:

```
mkdir -p ~/.hai-guardian
cat > ~/.hai-guardian/platform.json <<'EOF'
{"url": "https://api.<stage>.app.holisticai.io", "token": "<your key>", "assetId": "<your asset id>"}
EOF
chmod 600 ~/.hai-guardian/platform.json
```

The mode matters: the plugin ignores this file unless it is unreadable by other
accounts, and records why in `~/.hai-guardian/hook.log` if it is not. Exporting
`HOLISTIC_URL`, `HOLISTIC_TOKEN` and `HOLISTIC_ASSET_ID` in the environment also
works and takes precedence when all three are set.

### Claude Code

```
claude plugins marketplace add https://github.com/holistic-ai/hai-marketplace
claude plugins install hai-guardian@hai-marketplace \
  --config holistic_url=https://api.<stage>.app.holisticai.io \
  --config holistic_token=<your key> \
  --config holistic_asset_id=<your asset id>
```

There is nothing to edit in `settings.json`. To change the values later, run
`/plugin`, pick **hai-guardian**, then **Configure**.

### Codex CLI

Codex aborts a marketplace clone after 30 seconds. The marketplace no longer
carries the model (the plugin fetches it on the first session, see "Model
download" below), so the URL form fits on a normal connection; if it times out,
add it from a local clone instead:

```
git clone --depth 1 https://github.com/holistic-ai/hai-marketplace ~/hai-marketplace
codex plugin marketplace add ~/hai-marketplace
codex plugin add hai-guardian@hai-marketplace
```

Codex stores no plugin settings of its own, so configure it with the credential
file described under "Codex, Antigravity and Cursor" below. Hooks run in both
the TUI and `codex exec`.

Codex asks you to review the hooks when it first starts with the plugin, and
again after every update. Pick **Trust all and continue**. Until then it runs none
of them and nothing is checked; `codex exec` cannot ask, and only prints
`hook: SessionStart Failed`.

### Cursor

No CLI. Register this repository as a plugin marketplace in **Settings →
Plugins → Add Marketplace**, or for development place it as a real directory
under `~/.cursor/plugins/local/`, because Cursor rejects a symlink there.
Configure it with the credential file described under "Codex, Antigravity and
Cursor" above.

### Antigravity (`agy`)

```
agy plugin install <path to a checkout of this marketplace>/plugins/hai-guardian
agy plugin enable hai-guardian
```

The `enable` is not optional: `agy plugin install` registers the plugin under a
key Antigravity itself does not read, and `enable` writes the one it does.
Configure it with the credential file described under "Codex, Antigravity and
Cursor" above. Tool calls are scored and blocked on this host; prompts are not
scored.

`agy` keeps its own copy of the plugin, so after an update of the checkout run
both commands again. Versions up to 0.4.27 block nothing on `agy` 1.5.25 or later.

### Grok Build

No CLI. Register this repository as a Grok plugin marketplace and configure it
with the credential file described under "Codex, Antigravity and Cursor" above.
Hook execution on this host has not been verified.

### Not supported

**Gemini CLI.** It drops the arguments the hooks pass, so nothing runs, and
Google is retiring the client in favour of Antigravity.

**Cowork / Desktop app.** The sandbox does not mount user settings
([#40495](https://github.com/anthropics/claude-code/issues/40495)) and plugin
hooks are filtered out by `--setting-sources user`
([#27398](https://github.com/anthropics/claude-code/issues/27398)). Use a CLI
host on the same machine.

## Confirming it works

The plugin shows nothing when a session starts. To see its status, run the first command, start one new session and no other, then run the second:

```
$ touch /tmp/guardian-check
$ find ~/.hai-guardian/sessions -name banner.txt -newer /tmp/guardian-check -exec head {} +
✓ Guardian active v0.4.11 · Support Copilot
[Default policy] data_leakage, prompt_injection, toxicity
```

If the second command prints nothing, the plugin did not run in the new session, and nothing is checked there. An install that has no binary for your platform says so at the end of `~/.hai-guardian/hook.log`, which also keeps the status lines of earlier sessions.

The version is whichever one you installed. The name after the dot is your
asset, and the bracketed name is the policy it resolved. Seeing your own two
names there is the confirmation that the token and asset ID both landed.

If it says `inactive`, it names the reason. If it says `partial`, the policy
is in force but the model is not on disk yet, so only the pattern-based checks are
running.
Policy is fetched only at session start, so change a value and open a new
session.

### Model download

The model (about 340 MB) is not part of the plugin install. The first session
starts downloading it in the background into `~/.hai-guardian/model/`, from
this same marketplace repository, and says so in the `partial`
line; neural scoring starts with the first tool call after it lands. One copy
serves every install and every host on the machine. The download uses `git`,
with the same credential your marketplace clone used.

On a machine that cannot reach GitHub from a background process, place the
model there by hand: `<repo>` and `<ref>` are the `repo` and `ref` in the
plugin's `plugin/model.json`, and the directory must be named after the ref.

```
git init ~/.hai-guardian/model/<ref> && cd ~/.hai-guardian/model/<ref> && git fetch --depth 1 --no-tags <repo> refs/model/<ref> && git checkout FETCH_HEAD
```

`~/.hai-guardian/model/fetch.log` records every attempt.

## Update

```
claude plugins marketplace update hai-marketplace
claude plugins update hai-guardian@hai-marketplace
```

Codex has no plugin-level update: refresh the marketplace with
`codex plugin marketplace upgrade`, then `codex plugin add` again, then open
`codex` once and trust the hooks. Antigravity and Cursor re-install from a
refreshed directory.

## Uninstall

```
claude plugins uninstall hai-guardian@hai-marketplace
rm -rf ~/.hai-guardian
```

## Platforms

macOS (Apple Silicon), Linux x86_64, Windows x86_64.

## Verticals

Jailbreak, Prompt Injection, Toxicity, Bias, Data Leakage, Agent Decision,
Custom Control.

## License

Copyright Holistic AI. All rights reserved.
