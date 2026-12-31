# How the Bots page works

This is for developers and operators. To use the page, see the [README](../README.md).

## Pages

| Page | What it does |
| --- | --- |
| Allow | Shown first to an account that has no access yet, if the operator lets accounts allow themselves |
| Create | A face (color, shape or a picture), an optional name and task, four suggestions. The rest has defaults: the Host's model, no skills, every offered tool except `bash` and `external_write`. |
| List | One card for each Bot with its state. |
| Chat | History, sending, the live reply, joining a reply again, three starters in an empty chat, blocked and paused Bots, retry of a stopped queue |
| Settings | Face, name, instructions, model, skills, tools, MCP tools, deletion. Only a stopped Bot can be saved, and never over a change made elsewhere. |
| Items | Load, create, move, ask, close. Nothing loads without a click, because loading wakes the Bot. |
| Files | List, preview and download what a Bot wrote |

A face shows what its Bot does. It sleeps with the Bot and thinks while the Bot works. In a chat it also jumps once when a reply is done. It does not move if the system asks for reduced motion. A picture, or an emoji from an earlier version, stays as it is.

## How it works

```
browser page --> Next.js proxy or nginx --> Gateway, /api/extensions/bots/<operation> --> desk.py --> host.py
```

- `router.py` forwards a fixed list of operations: `access`, `connect`, `bots`, `history`, `send`, `stream`, `options`, `create`, `update`, `delete`, `retry`, `files`, `file`, `items` and `item`. The page uses all of them. The route builds the request for the desk from nothing: the account from `resolve_principal`, the browser's `Origin`, the two session cookies, the CSRF header, and a JSON body with exactly the known fields and types. A body has at most 8 KiB, or 32 KiB for `create` and `update` because of the picture.
- `create` needs an `id`, a UUID. After an unknown end the page repeats the same request with the same `id`, also after the form was left and opened again, so it never makes a second Bot. A reload of the browser forgets it. See [the desk](https://github.com/YukoOshima/deerflow-bot-host/blob/main/REFERENCE.md#native-deerflow-workspace).
- `access` says whether the account may have Bots: `ready`, `needed` or `closed`. The page asks if there is no Bot or if one is on hold, and again every 15 seconds while a Bot stays on hold in spite of `ready`. `connect` is the button **Allow Bots**. The desk creates the token with the session of the user and hands it to the Host. This route passes on the state only, so the token never reaches the browser. An older desk answers 404, and the page then works as before.
- The desk decides about access, as before. It asks the Gateway about the session on every request and every 30 seconds of an open stream.
- The route has four parts: `operations.py` is the table with everything that differs between two operations, `router.py` checks a request, `desk.py` sends it, and `answers.py` turns a refusal of the desk into one of this route.
- `static/` has plain modules without a build step or a framework; `page.mjs` is the entry. `chat/`, `settings/`, `items/` and `files/` are the parts of the page, with `list.mjs` and `create.mjs`. They use `desk/` (requests, and the check of every answer), `ui/` and `markdown/`, which know nothing about them. `shell/` has the session, the notices and the access. A part keeps what it must remember with `session.own`, and no other part reads it. A test checks these directions. All state is inside `mount`, because the browser imports the module once per document and keeps it after a sign-out.

| Answer of the route | Meaning | What the page does |
| --- | --- | --- |
| 409 without a `code` | The Gateway: another account is signed in | Forgets everything and says so |
| 403 without a `code` | The Gateway: no CSRF cookie, so the user signed out | The same |
| 401 | The Gateway: the session ended | DeerFlow itself opens `/login` |
| 403 `session` | The desk did not accept the session. It is not passed on as 401, which would send a signed-in user to `/login`. | Forgets everything and says so |
| 403 `no_access` | The desk refused | Forgets everything and says so |
| 409 `conflict`, 400 `invalid` | The desk or the route: unknown Bot, the turn is over, or a message or change that is not accepted | Asks for the history again. After sending, says that the message was not accepted |
| 422 `limit` | Only for `create`: the account has 20 Bots, and nothing was stored | Keeps the entries and asks the user to delete a Bot first |
| 501 `unsupported` | For `access` and `connect`: an older desk | Goes on without the button |
| 404 `missing`, 413 `large`, 501 `unsupported` | Only for `files` and `file`: no such file, a file of more than 5 MB, or a Host that cannot show files. An older desk answers `files` with 404, which is `unsupported` too. | Says so. The chat goes on |
| 503 `unavailable` | No usable answer of the desk | Keeps the page and says so. It repeats reads and joins by itself, and never a message or a change. For `update`, `delete` and `retry` this code means that nothing was done, and the page offers the same action again |
| 412 `stale` | The settings or the Bot changed since the page read them | Settings: keeps the draft, blocks saving, and offers to load the current settings. Items: closes them |
| 504 `no_answer` | Only for `connect`, `create`, `update`, `delete`, `retry`, `items` and `item`: the desk got the request, and no answer came back. The change may be stored. | Says that the end is unknown. `create` and `item` are repeated with the same body, and only by a click. `update` and `delete` read the list again. `retry` is not offered again before the Host gives a new token |

**Items.** A refusal of `items` or `item` by the desk also has `outcome`: `unchanged` or `unknown`. It has `error` with the reason from the [Item API](https://github.com/YukoOshima/deerflow-bot-host/blob/main/REFERENCE.md#item-api-of-the-desk), if the desk gave a known one. If the Bot refused the change, `message` says why: 409, 422, or 404 with the code `refused`. Nothing else from the answer of the desk is passed on.

**Waiting times.** The route waits 6 seconds for the list and the history, 15 for `access`, `send`, `stream`, `delete`, `retry` and `files`, 25 for `options`, `connect`, `create`, `update` and `file`, and 55 for Items, which can wait behind a running turn. The page's own limit for Items is 60 seconds. The Next.js proxy ends a silent request after 30 seconds, so behind it a slow Item request ends with a 500 of the proxy, and its outcome is unknown. If the browser leaves early, the route ends its request to the desk, except for `stream`. This was tested with the fake desk only.

## Limits

Confirmed in DeerFlow `0995c4653`:

- **Frame and title.** The host draws a breadcrumb, a fixed title and a padded column of at most `max-w-6xl` inside its own scroll area (`frontend/src/components/workspace/plugin-page.tsx:37-43`). The page cannot name the open Bot there. The surface gets no height, so the text field follows the messages instead of staying at the bottom of a short chat.
- **No address for one Bot.** A surface has one address (`frontend/src/core/extensions/pages.ts:5`), and `SurfaceContext` has no address parameters (`frontend/src/core/extensions/contracts.ts:16`). After a reload the user clicks the Bot again. The page could keep the Bot in the hash of the address by itself; this was not tried.
- **Own components.** The page is in a shadow root (`frontend/src/core/extensions/surfaces.ts:14`). It inherits the CSS variables, so colors fit, but it cannot use DeerFlow's components, Markdown view or translations. The page has a small Markdown view of its own.
- **Sidebar.** The entry is in the group "Extensions" below the navigation (`frontend/src/components/workspace/plugin-navigation.tsx:28`), not beside Chats.
- **No handover of a selected passage.** The only slot is `page` (`contracts.ts:11`). An action in a chat gets the thread and its messages (`contracts.ts:58`), not a selection, and it cannot open the page.
- **A late notice of an account change.** The host reads the user again when a tab becomes visible, at most once a minute (`frontend/src/core/auth/AuthProvider.tsx:215-243`), and then mounts the page for the new user. Until then the page has to ask. The page asks every 2 to 3 seconds, and every half second for at most 10 seconds after a message was accepted, while its Run has not started.
- **Shortcuts.** DeerFlow ignores most of its shortcuts while the user types in a text field. It cannot see a field in a shadow root (`frontend/src/hooks/use-global-shortcuts.ts:38-46`), so Ctrl+Shift+N in the middle of a message would open a new chat. The page keeps these keys to itself. Each new field needs the same.
- **Size of the files.** At most 4 MiB for each file, 16 MiB and 256 files for a package, and only listed file types (`backend/packages/harness/deerflow/extensions/browser_assets.py:15-36`).
- **Plain HTTP only.** The host refuses WebSocket routes (`backend/packages/harness/deerflow/extensions/gateway.py:283`). Streams are enough here.

Limits of the page itself:

- **A click on Allow Bots can leave a spare token.** If DeerFlow creates the token but its answer is lost, or if the revocation of an unused token fails, that token can stay valid for up to 90 days. The page cannot show or revoke it. [Accounts and tokens](https://github.com/YukoOshima/deerflow-bot-host/blob/main/OWNER.md) says how to find it.
- **Language change.** The host mounts the surface again when the language changes (`frontend/src/components/workspace/plugin-surfaces.tsx`, the effect of `Surface`). The open Bot and every draft are lost.
- **Drafts.** Unsent messages, the form for a new Bot, unsaved settings and an Item change without a sure result stay while the page is open. Unsaved settings keep the version that they were opened with, so they cannot replace newer ones. A reload, or a change of the account, forgets all of them.
- **Markdown.** `static/markdown/` covers what models usually write: headings, lists, quotes, tables, code, emphasis and links. It is not all of CommonMark, and it has no formulas and no colors in code. HTML stays text. A picture from another server is shown as a link, so that reading a reply tells no server about it.
- **Files.** The page lists and opens what the Bot wrote below `outputs` and `workspace` in the owner's own conversation: the 200 newest files among at most 5,000 entries and 8 levels of folders, and no names that start with a dot. A file of more than 5 MB is listed but cannot be opened or downloaded. Text, Markdown, PNG, JPEG, GIF and WebP have a preview. Any other file can only be downloaded, and nothing opens as a page of DeerFlow. `host.py` reads the files from its disk without waking the Bot. It does not follow links. With the Kubernetes backend, the files are not on that disk, and the page says so.
- **Long chats.** The page shows the latest 50 turns. An older one disappears as soon as a new one arrives.
- **Name in the frame.** The title of DeerFlow stays above every page.

What would need a core change: a supported address parameter for a surface, a full-height surface that sets its own title, a selection in the context of a chat action, and a place beside Chats. Nothing in the data path needs one.

## Tests

Run them in the environment of a DeerFlow checkout, with Node.js 22 or newer on the `PATH`:

```sh
uv run --project /path/to/deer-flow/backend --no-sync python -m pytest -q tests
```

They use a fake desk over real sockets and a small stand-in for the DOM. The [browser drills](https://github.com/YukoOshima/deerflow-bot-host/tree/main/extension_drill) are in the Bot Host repository, because they need a running Bot Host. They cover two real accounts, sign-outs, a revoked session, and classic chats with the extension off and on. Their [README](https://github.com/YukoOshima/deerflow-bot-host/blob/main/extension_drill/README.md) has the results and what was not tested.
