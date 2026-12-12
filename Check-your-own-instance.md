The package comes with the check behind the first of the numbers in
[What was tested](https://github.com/hobbes-x/stellar-aio-mcp/wiki/What-was-tested) (every mode of every site). It starts the server the way an MCP client does and calls its tools, so it checks what a
model would get. It uses the
same key and settings as the server (`STELLAR_API_KEY` or `STELLAR_ENV_FILE`, and so on).

    stellar-aio-mcp-check                          # reads only
    stellar-aio-mcp-check --write --sites Macys,Target
    stellar-aio-mcp-check --write --all-sites
    stellar-aio-mcp-check --cleanup                # after a run that died

With [uv](https://docs.astral.sh/uv/) nothing has to be installed first; the options go after
the command:

    STELLAR_ENV_FILE=/path/to/stellar.env uvx --from stellar-aio-mcp stellar-aio-mcp-check

Keep the key in a file, as here, rather than typing it on the command line, where the shell
would keep it in its history ([Setup](https://github.com/hobbes-x/stellar-aio-mcp/wiki/Setup) says how).

- **Without `--write` it changes nothing.** It calls every reading tool and checks that each
  answers, that no answer is larger than a model can read, that none shows a webhook, a password,
  a cookie, a card or a token, and that an argument a tool does not have is refused.
- **With `--write`** it makes one task group per site, named `zz-mcp-check` (`--name` changes
  that), and in it one stopped task per mode. Each task is read back and compared with what was
  sent, edited, read back again; one is deleted through the preview and the confirmation; then
  the group is deleted. It also checks that a wrong field name, a profile and a proxy group that
  do not exist are refused before anything is sent.
- **It never starts a task.** It never touches a task group of yours, a tag group, a backup,
  cookies or updates, and it does not run while a group of the scratch name exists.
- A mode that needs a profile, a proxy group or an account gets one from your instance by
  reference; a stopped task does nothing with it. Products, links and texts are made up.
- It prints sites, modes, field names and counts, never a key, an email or a name from your
  instance. The details go to `stellar-aio-mcp-check.json` (`--results`); the exit status is 1 when a
  check failed. A mode the app refuses to create (it needs an account and the instance has none
  for the site, say) is listed as not checked and is not a failure.
- All sites take about 17 minutes (79 sites, 222 modes): writes are paced at one a second to stay
  under the API's limit of 60 a minute.
