# ladocs-cli

A command-line client for [La Suite Docs](https://github.com/suitenumerique/docs). Search, read, create, update, move and trash documents from a shell, with markdown in and out. One bash script; needs `bash`, `curl` and `jq`.

```
ladocs search "runbook"                   id<TAB>title
ladocs read DOC_ID > page.md              markdown to stdout
ladocs update DOC_ID < page.md            replace content in place, same id and URL
ladocs create "Title" PARENT_ID < new.md  prints the new id
ladocs ls [PARENT_ID] | tree PARENT_ID | move | rename | trash | restore | url | versions
ladocs raw GET /documents/DOC_ID/         any other external API call, with auth
```

Output is tab-separated so it pipes: `ladocs search foo | head -1 | cut -f1`.

## Install

```bash
git clone https://github.com/MashdorDev/ladocs-cli
ln -s "$PWD/ladocs-cli/ladocs" ~/.local/bin/ladocs
mkdir -p ~/.config/lasuite-docs
cp ladocs-cli/auth.env.example ~/.config/lasuite-docs/auth.env
chmod 600 ~/.config/lasuite-docs/auth.env   # then fill it in
ladocs login
```

`ladocs login` runs the OAuth device flow: it prints a URL and a code, you approve in a browser, and the tokens land in `token.json` next to `auth.env`. Refresh is automatic after that. Every setting can also come from the environment, and `LADOCS_AUTH_FILE` points at a different file, so one file per instance is enough to switch between several.

## Server side

`ladocs` talks to Docs' external API (`/external_api/v1.0/`) with an OIDC access token, which needs Docs running in resource-server mode. See [docs/resource_server.md](https://github.com/suitenumerique/docs/blob/main/docs/resource_server.md) upstream:

- `OIDC_RESOURCE_SERVER_ENABLED=True` plus the `OIDC_RS_*` and introspection settings.
- `EXTERNAL_API` allowing the actions you want: documents `list`, `retrieve`, `search`, `children`, `formatted_content`, `content` (for `update`), `move`, `partial_update`, `destroy`, `restore`, `versions_list`, and users `get_me`. An action missing there answers 403.
- An OIDC client with the device authorization grant enabled. Use the same client Docs introspects with (`OIDC_RS_CLIENT_ID`), since providers such as Pocket ID only let a client introspect its own tokens.

Commands that need more than that:

| Command | Needs |
|---|---|
| `create` without a parent | `LASUITE_S2S_TOKEN`, Docs' server-to-server token for `create-for-owner`. With a `PARENT_ID`, `create` uses your own token and the `children` action instead, then writes the content through the same endpoint as `update` |
| `update` | `PUT /documents/{id}/content/`, which upstream Docs does not have yet. It is in [MashdorDev/docs#1](https://github.com/MashdorDev/docs/pull/1) |
| `versions` (Docs 6.x), `restore DOC VERSION` | `LADOCS_SSH_HOST`: SSH access to the Docs host, where they run in the backend container's Django shell |

### Pocket ID

Pocket ID reads client credentials only from HTTP Basic, while Docs sends them in the introspection request body, so introspection fails until Docs is patched to send Basic auth.

## Notes

- Write one line per paragraph. Docs turns every newline inside a paragraph into a hard line break, so markdown wrapped at 80 columns comes out broken mid-sentence. Code blocks are fine.
- `update` reads the doc back twice and fails if the words differ, which catches an open editor session overwriting the write.
- Failures already explained on stderr (a 404, an expired sign-in) exit 3, other errors exit 1 or 2.

## License

MIT
