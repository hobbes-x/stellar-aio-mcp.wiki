The connector runs on your computer, next to your MCP client. It talks to Stellar's Public API
(`https://api.stellaraio.com/v1`), and the API passes each request on to a running Stellar
desktop app, called an instance. The app does not have to be on the same computer as the
connector. A closed app is not listed and cannot be reached.

## 1. What you need

- A Stellar AIO desktop app that has the Public API (Settings, Account, Public API). Version
  4.1.1 was used here.
- An MCP client that starts local servers: Claude Code, Claude Desktop or another.
- [uv](https://docs.astral.sh/uv/). It fetches and runs the package, and a Python for it when
  the computer has none that fits. Without uv, run `pip install stellar-aio-mcp` on Python 3.12
  or newer and use the command `stellar-aio-mcp` wherever this page says `uvx stellar-aio-mcp`.

## 2. Make a key in Stellar

On every computer whose app you want to reach:

1. Open Stellar and go to Settings, Account, Public API.
2. Create a key and choose its scopes. The key is shown once: copy it now.
3. Turn on **Allow Public API**.

| Scope | Allows | Tools that need it |
| --- | --- | --- |
| `read` | Instances, task groups, tasks, statuses, logs, schema, names of proxy and profile groups | `list_instances`, `list_task_groups`, `list_harvesters`, `list_tasks`, `get_task`, `group_statuses`, `task_log`, `group_log_summary`, `site_schema`, `list_proxy_groups`, `list_profile_groups` |
| `orders` | Checkouts and declines | `list_orders`, `orders_summary`, `list_declines` |
| `accounts` | Listing accounts and clearing their cookies | `list_account_groups`, `clear_account_cookies` |
| `tags` | Tag groups and their products | `list_tag_groups`, `tag_group_products`, `create_tag_group`, `add_tag_products`, `replace_tag_products`, `delete_tag_products` |
| `tasks.write` | Creating, editing and deleting tasks and task groups | `create_task_group`, `rename_task_group`, `delete_task_group`, `create_tasks`, `edit_tasks`, `delete_tasks` |
| `tasks.run` | Starting, stopping and restarting tasks | `start_tasks`, `stop_tasks`, `restart_tasks` |
| `app` | Backups and updates | `list_backups`, `create_backup`, `check_update`, `install_update` |

The table follows the API's own description of each call. Two tools read more than their own
row: `create_tasks` and `edit_tasks` look up the profiles, the proxy groups and the accounts a
task names, so they also read with `read`, and with `accounts` when an account is named.
`group_statuses` names the account a task is using when the key has `accounts`, and gives the
account's id when it has not. After a start, `start_tasks` and `restart_tasks` look at the Shape
harvesters, which is a read (`read`).

A key with only `read` and `orders` gives a connector that can look but not change anything.
Start with that, and add scopes when you want it to act. Delete a key in the app to revoke it at
once.

The key goes in the MCP client's configuration or in a file (step 4), never in a chat: Stellar's
own guide says to keep it out of AI chats, screenshots and shared code.

## 3. Add the server to your MCP client

**Claude Code**

    claude mcp add stellar -e STELLAR_API_KEY=<your key> -- uvx stellar-aio-mcp

`claude mcp list` then says whether `stellar` is connected. A new session has its tools.

**Claude Desktop**

Settings, Developer, Edit Config leads to the file `claude_desktop_config.json`. Add the server
under `mcpServers` and restart the app:

    {
      "mcpServers": {
        "stellar": {
          "command": "uvx",
          "args": ["stellar-aio-mcp"],
          "env": { "STELLAR_API_KEY": "<your key>" }
        }
      }
    }

**Another client**

The command is `uvx`, its argument `stellar-aio-mcp`, and the key goes in the environment
variable `STELLAR_API_KEY`. The server speaks MCP over stdio.

If the client cannot find `uvx`, give the full path as the command; `which uvx` prints it.

## 4. Keep the key out of the client's configuration (optional)

**In a file.** Write the key in a file of `STELLAR_...=value` lines, outside any repository:

    STELLAR_API_KEY=<your key>

Make it readable by you only, and give the server the file instead of the key:

    chmod 600 /path/to/stellar.env
    claude mcp add stellar -e STELLAR_ENV_FILE=/path/to/stellar.env -- uvx stellar-aio-mcp

The file can hold the other settings of step 6 as well. A variable set in the environment wins
over the same one in the file.

**In 1Password.** Set `STELLAR_API_KEY_REF` to the key's reference (`op://Vault/item/credential`)
instead. The server reads the key once with the 1Password CLI (`op`) on the first tool call and
keeps it in memory only, so the key is in no file.

## 5. See that it works

1. Ask the client: "Which Stellar instances are online?" The answer comes from `list_instances`
   and names each open app with its version and the number of its running tasks.
2. Run the check that changes nothing
   ([Check your own instance](https://github.com/hobbes-x/stellar-aio-mcp/wiki/Check-your-own-instance)):

       STELLAR_ENV_FILE=/path/to/stellar.env uvx --from stellar-aio-mcp stellar-aio-mcp-check

   It calls every reading tool the way a model would and says what failed.
3. If no instance is listed or a call is refused, look in
   [Troubleshooting](https://github.com/hobbes-x/stellar-aio-mcp/wiki/Troubleshooting).

## 6. Several instances, and the time zone

| Variable | Meaning |
| --- | --- |
| `STELLAR_API_KEY` | The API key. |
| `STELLAR_ENV_FILE` | Instead of the key: a file of `STELLAR_...=value` lines (step 4). |
| `STELLAR_API_KEY_REF` | Instead of the key: its 1Password reference (step 4). |
| `STELLAR_INSTANCES` | Optional names for your instances: `office=<instance id>,server=<instance id>`. The ids come from `list_instances`. |
| `STELLAR_TIMEZONE` | Optional zone for times, e.g. `America/New_York`. Default: the zone of the computer the connector runs on. |

While exactly one instance is online, `instance` can be left out of every call. With several
online, a call that names none is refused and the answer lists them; give an id, or a name you
set in `STELLAR_INSTANCES`.

Times in arguments are epoch milliseconds or ISO 8601. Without a zone they are read in your
zone, and answers show times in your zone.

## 7. Decide what the client may do without asking

Your MCP client asks before each tool call unless you have allowed that tool. The server marks
every tool as reading, writing or destructive, and
[Using it](https://github.com/hobbes-x/stellar-aio-mcp/wiki/Using-it) lists them that way.

- Allow the reading tools freely. They change nothing.
- Think before allowing the writing tools. `start_tasks` and `restart_tasks` can check out and
  spend money.
- The destructive tools show what they would do and change nothing until they are called again
  with `confirm=true`.

## 8. Updating

uvx keeps the version it fetched first. To move to another, change the argument in the client's
configuration and restart the client:

- `stellar-aio-mcp@latest` runs the newest version at every start.
- `stellar-aio-mcp==0.4.0` runs that version until you change it.

Read [what changed](https://github.com/hobbes-x/stellar-aio-mcp/blob/main/CHANGELOG.md) first:
this is a tool that can start tasks.

## 9. Removing it

Take the server out of the client (`claude mcp remove stellar` in Claude Code) and delete the
key in the Stellar app.
