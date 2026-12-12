The package also holds the client the server is built on: `stellar_aio.client.StellarClient`,
async, on [httpx](https://www.python-httpx.org/). It can be used without MCP.

    import asyncio
    from stellar_aio.client import StellarClient, StellarError

    async def main():
        stellar = StellarClient("<your key>")
        try:
            for instance in await stellar.instances():
                print(instance["id"], instance["appVersion"], instance["runningTasks"])
        except StellarError as error:
            print(error.code, error.message, error.hint)
        finally:
            await stellar.aclose()

    asyncio.run(main())

Install it with `pip install stellar-aio-mcp` or `uv add stellar-aio-mcp` (Python 3.12 or
newer).

## What the client does

- **One method per call of the API**, each returning what the API gives under `data`.
- **The key stays out of sight.** It is sent in the `Authorization` header only, and neither
  `repr` nor an error shows it. `api_key` can be a function that returns the key, for a key
  that is fetched when it is first needed.
- **Every write carries an `Idempotency-Key`**, so a repeated request cannot run a change
  twice. The writing methods take `idempotency_key` when you want to choose it.
- **Waiting and trying again**, where that is safe:

  | The API says | The client |
  | --- | --- |
  | `rate_limited` | Waits as long as the API asks and tries again, twice at most, when the wait is no longer than `max_wait` (30 seconds unless you set it). |
  | `unavailable`, `request_in_progress` | Tries again after one, two and three seconds. |
  | `instance_timeout` | Tries a read once more. A write is never repeated: it may have gone through. |
  | Nothing (the network failed) | Tries a read once more. A write is never repeated. |

- **Errors are `StellarError`**, with `code`, `message`, `status`, `retry_after` and `hint`,
  which says in a sentence what the code means. A network failure has the code `network`, and
  its message is the kind of failure only.

## What the client does not do

It does not check a task's settings. `create_tasks`, `edit_task` and `bulk_edit` send what they
are given, and the API stores almost anything. The checks described in
[How settings are checked](https://github.com/hobbes-x/stellar-aio-mcp/wiki/How-settings-are-checked)
belong to the MCP server (`stellar_aio_mcp.fields`). It hides nothing either: a task read with
`task` comes with its settings as the API gives them.

## The methods

Every method takes the instance's id first, except `instances`.

| For | Methods |
| --- | --- |
| Instances | `instances` |
| Task groups | `task_groups`, `create_task_group`, `rename_task_group`, `delete_task_group` |
| Tasks | `tasks` (one page), `all_task_ids`, `task`, `create_tasks`, `edit_task`, `bulk_edit`, `bulk_delete` |
| Running | `run_group` and `run_task` with the action `start`, `stop` or `restart`; `statuses` |
| Logs | `task_log`, `group_log_summary` |
| Sites | `sites`, `site_schema` |
| Proxies, profiles, accounts | `proxy_groups`, `profile_groups`, `account_groups`, `clear_cookies`, `clear_group_cookies` |
| Checkouts | `orders`, `orders_summary`, `declines`, `events` |
| Tag groups | `tag_groups`, `create_tag_group`, `tag_products`, `add_tag_products`, `replace_tag_products`, `delete_tag_products` |
| The app | `backups`, `create_backup`, `update_status`, `install_update` |

`request(method, path, params=..., body=...)` sends any other call the same way.

## The event stream

`events(instance)` yields `(event, data)` from an instance's event stream until the stream
closes. The events are `ready`, `checkout`, `decline`, `threeds`, `stock` and `end`.

    async for event, data in stellar.events(instance_id):
        if event == "checkout":
            print(data)

Nothing is replayed after a dropped connection: read what was missed from `orders` and
`declines` with `since`. Stellar sends a keep-alive every 20 seconds, and a stream that stays
silent for `quiet_seconds` (90 unless you set it) counts as broken and raises `StellarError`. A
key can hold five streams open at a time.
