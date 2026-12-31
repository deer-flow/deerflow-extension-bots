# Bots for DeerFlow

Chat with your own Bots in [DeerFlow](https://github.com/bytedance/deer-flow). A Bot keeps its memory and files, sleeps when it is idle, and wakes for your next message.

![Create a Bot, tell it something, open a file that it wrote, let it sleep, and ask again](https://raw.githubusercontent.com/deer-flow/deerflow-extension-bots/main/docs/images/demo.gif)

The recording uses a real model. Waiting times are shortened. There is also a [sharper video](https://github.com/deer-flow/deerflow-extension-bots/blob/main/docs/images/demo.mp4).

This extension is the page. The Bots run in a separate program, the [Bot Host](https://github.com/YukoOshima/deerflow-bot-host). The setup below installs both on a Mac. DeerFlow itself is not changed.

This is an early version for [RFC #9332](https://github.com/bytedance/deer-flow/issues/9332). Use it on a development machine that you trust.

## One-Line Agent Setup

Give this sentence to Claude Code, Codex, Cursor or another coding agent on your Mac:

```text
Help me set up DeerFlow Bots by following https://raw.githubusercontent.com/YukoOshima/deerflow-bot-host/main/Install.md
```

The agent prepares everything and gives you one command to run. You type your model key there yourself, so the agent never sees it.

## Quick Start

You need a Mac with a running Docker, Git, `uv`, Node.js 22 or newer, pnpm and nginx, and the key of a model with an OpenAI-compatible API.

**1. Get DeerFlow.** If you have a checkout of `main` with a `config.yaml`, only set `DEER_FLOW` to its path.

```sh
DEER_FLOW="$HOME/deer-flow"
git clone https://github.com/bytedance/deer-flow.git "$DEER_FLOW"
make -C "$DEER_FLOW" config
```

**2. Install the Bot Host and this page.** The command asks a few questions first.

```sh
git clone https://github.com/YukoOshima/deerflow-bot-host.git "$HOME/deerflow-bot-host"
"$HOME/deerflow-bot-host/deploy/quickstart" "$DEER_FLOW"
```

**3. Start DeerFlow.** The first command stops it if it is running.

```sh
make -C "$DEER_FLOW" stop
make -C "$DEER_FLOW" dev
```

Open <http://localhost:2026>, sign in, open **Bots** in the sidebar and press **Allow Bots**. The first reply takes longer, because the Bot has to start.

- **DeerFlow must run outside Docker**, with `make dev` or `make start`. It needs `main`; release 2.2.0 is too old.
- **All Bots use your model key.** The setup asks whether every account of this DeerFlow may use Bots. Answer no if people whom you do not trust can register. Then you [add each account](https://github.com/deer-flow/deerflow-extension-bots/blob/main/docs/install.md#accounts) yourself.
- **The normal chats of DeerFlow need a model of their own.** The Bots do not use it. Add it under `models:` in `config.yaml`. Do not use `make setup` for this after step 2: it writes a new `config.yaml`, and the Bots page and your other settings are lost.
- **Allow Bots lasts 90 days.** After that the Bots pause until you press it again.

Something does not work? See the [common problems](https://github.com/deer-flow/deerflow-extension-bots/blob/main/docs/install.md#if-something-does-not-work).

## How to use it

1. Open **Bots** in the sidebar. Choose a face and a name, then press **Get started**.
2. Write to the Bot. Tell it what to remember, or ask it to write a file.
3. Press the path of a file in a reply, or **Files** above the chat, to read or download it.
4. Leave whenever you like. An idle Bot goes to sleep. Your next message wakes it, and it still knows what you told it.

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/deer-flow/deerflow-extension-bots/main/docs/images/create.png" alt="The form for a new Bot with faces, colors and a name"><br><b>Create.</b> A face and a name are enough.</td>
    <td width="50%"><img src="https://raw.githubusercontent.com/deer-flow/deerflow-extension-bots/main/docs/images/chat.png" alt="A chat with a formatted reply that names a file"><br><b>Chat.</b> Replies show headings, tables and links to files.</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/deer-flow/deerflow-extension-bots/main/docs/images/file.png" alt="A file of the Bot open on top of the chat, with a download button"><br><b>Files.</b> Read or download what the Bot wrote.</td>
    <td><img src="https://raw.githubusercontent.com/deer-flow/deerflow-extension-bots/main/docs/images/list.png" alt="The list of Bots with one sleeping Bot"><br><b>List.</b> Every Bot with its state.</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/deer-flow/deerflow-extension-bots/main/docs/images/items.png" alt="Two planned Items above the chat"><br><b>Items.</b> Work records of the Bot, and questions for you.</td>
    <td><img src="https://raw.githubusercontent.com/deer-flow/deerflow-extension-bots/main/docs/images/settings.png" alt="The settings of a Bot with face, name and instructions"><br><b>Settings.</b> Change the face, task, model, skills and tools.</td>
  </tr>
</table>

## Documentation

| Topic | Guide |
| --- | --- |
| Install by hand, accounts, common problems | [docs/install.md](https://github.com/deer-flow/deerflow-extension-bots/blob/main/docs/install.md) |
| Parts of the page, requests, limits, tests | [docs/design.md](https://github.com/deer-flow/deerflow-extension-bots/blob/main/docs/design.md) |
| Settings, backups and upgrades of the Bot Host | [DEPLOY.md](https://github.com/YukoOshima/deerflow-bot-host/blob/main/DEPLOY.md) |
| Why it is an extension | [Proposal #10035](https://github.com/bytedance/deer-flow/issues/10035) |

## License

MIT, see [LICENSE](https://github.com/deer-flow/deerflow-extension-bots/blob/main/LICENSE).
