# Install by hand, and common problems

The [README](../README.md) has the short way. It sets up the Bot Host and this page with one command.

## What fits together

- **DeerFlow version.** The page needs `requestBackend`, which came after the 2.2.0 release. DeerFlow 2.2.0 has `deerflow-extension-api` 0.2.9, so the package asks for 0.2.10 and that Gateway refuses it. Tested is `main` at `0995c4653`, `da3192c2b` and `9e30379a5` (all 0.2.16).
- **Run DeerFlow with `make dev` or `make start`, not in Docker.** The Gateway reaches the Bot Host at `127.0.0.1` only, and a Gateway in a container has its own `127.0.0.1`.
- **Linux was not tried.** There the Bot Host refuses Docker Bots with a real model. See its [limits](https://github.com/YukoOshima/deerflow-bot-host/blob/main/DEPLOY.md#configure).
- **Package.** Releases are on [PyPI](https://pypi.org/project/deerflow-extension-bots/). The quickstart installs the newest release.
- **Models.** The Bots use the model that you give to the Bot Host. The normal chats of DeerFlow use the ones under `models:` in `config.yaml`. Edit that section by hand: `make setup` writes a new `config.yaml` without the Bots page.

## By hand

[Install the Bot Host](https://github.com/YukoOshima/deerflow-bot-host/blob/main/DEPLOY.md) with a desk, an `owner_gateway` and a `workspace_origin`. For the **Allow Bots** button, also set `self_enroll = true` under `[edge]`. Every account of this DeerFlow can then use Bots with your model key. Without it, add each account as described below. A Bot Host from before this setting does not start with it and says `invalid names or types in [edge]`; upgrade it first.

Then install the page in the DeerFlow checkout, and answer `y`:

```sh
make extension-install SOURCE="deerflow-extension-bots==0.1.1"
```

In the entry `bots` at the end of `config.yaml`, replace `config: {}` with `config: {desk_url: 'http://127.0.0.1:8787'}`, and restart DeerFlow. No host other than `127.0.0.1` is accepted.

## Accounts

The button **Allow Bots** gives the Bot Host a token of your account. The Host needs one because Bots also work while you are away: it asks DeerFlow with this token whether the account is still active. The token is valid for 90 days. After that the Bots pause, and the page shows the button again.

If `self_enroll` is off, there is no button. Create a token for each account and store it in a private file as in [step 4 of this guide](https://github.com/YukoOshima/deerflow-bot-host/blob/main/OWNER.md#deploy); the other steps are done. Then add the account and reload the page:

```sh
~/bot-host/current/deploy/botctl --instance ~/bot call host enroll-owner /absolute/path/of/the/token-file
```

## If something does not work

| What you see | What to do |
| --- | --- |
| No **Bots** in the sidebar | `make extension-list` must show `bots enabled`. If it does not, for example after `make setup`, run the quickstart again. Look for `extension` in `logs/gateway.log`; a missing `desk_url` is reported there. Restart DeerFlow after every change of `plugins:`. |
| "Bot Host is not available" | `~/bot-host/current/deploy/botctl --instance ~/bot status` must show `edge` and `desk` as `running`; `start` in its place starts them, also after a restart of the Mac. The port in `desk_url` must be the one under `[desk]`. The output of both is in `~/bot/log`. |
| "You have no access to Bots here" | The address in the browser must be `workspace_origin`, here `http://localhost:2026`. If it is, `self_enroll` is off and the operator has not added this account. Restart the Bot Host after a change of its `config.toml`. |
| `make dev-daemon` says that port 8001 is in use right after `make stop` | Wait half a minute. |

More about the Bot Host: [settings, upgrades and backups](https://github.com/YukoOshima/deerflow-bot-host/blob/main/DEPLOY.md), and [accounts and tokens](https://github.com/YukoOshima/deerflow-bot-host/blob/main/OWNER.md). `DEER_FLOW_INTERNAL_BOT_DESK_URL`, which is described there, is not needed for this extension.
