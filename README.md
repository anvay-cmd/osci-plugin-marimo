# marimo plugin

Embeds [marimo](https://github.com/marimo-team/marimo) — reactive Python notebooks — as a side-panel iframe in OpenScientist.

## Surfaces

| Contribution | Path | Purpose |
|---|---|---|
| `bin/marimo-new` | `bin/marimo-new` | Create a new notebook in `$KIMI_WORK_DIR` (or `$PWD`). Falls back to a hand-written template when `marimo` isn't installed. |
| `bin/marimo-list` | `bin/marimo-list` | List notebooks under a directory by grepping for `import marimo` + `marimo.App`. |
| `server` | `bin/start-server` | Spawns `marimo edit --headless --no-token --host 127.0.0.1 --port $PORT $HOME` on the port plane-server allocates. |
| `ui` | `ui/index.html` | Wrapper iframe with a toolbar; embeds marimo's actual UI via cross-origin `<iframe>` to dodge proxy / WebSocket forwarding. |

## Prerequisites

```
pip install marimo            # or: pipx install marimo / uv tool install marimo
```

The bin scripts gracefully degrade when `marimo` isn't on PATH; the server bootstrap prints install instructions and exits 127 — the wrapper iframe surfaces that as a **Marimo server not running** error with a copy-pasteable command.

## Usage flow

```bash
"$PLANE_TOOL_BIN" plugins activate   marimo    # spawns the server
"$PLANE_TOOL_BIN" plugins iframe use marimo    # opens the side-panel tab
~/.openscientist/plugins/marimo/bin/marimo-new my-notebook   # creates ~/path/my-notebook.py
```

The toolbar inside the iframe shows the marimo server's host:port, has a **Refresh** button, and an **Open in new tab** button that pops the marimo URL out into the user's default browser.

## Why a wrapper iframe?

The plane-server proxy at `/plugins/marimo/proxy/*` only forwards plain HTTP. Marimo uses WebSockets for live cell sync; proxying that needs an `'upgrade'` event handler on the plane-server's HTTP server, which v1 doesn't have. Pointing the inner iframe at marimo's actual port (`http://127.0.0.1:<port>/`) bypasses the issue — same-machine cross-origin iframes are allowed by browsers, and marimo's frontend talks to its own server same-origin from its perspective.

The cost: `os.plugin.fetch()` (host-mediated, capability-gated) doesn't apply to the inner iframe's traffic. For marimo this is fine — the user already trusts marimo to render their Python.

## Roadmap

- v0.2: `bin/marimo-export` — export a notebook to HTML / Markdown
- v0.2: WebSocket forwarding in plane-server's reverse-proxy, so the iframe can live at the proxy URL and benefit from capability gating
- v0.3: deep-link a specific notebook into the iframe URL via marimo's `?file=` query
