    git clone https://github.com/hobbes-x/stellar-aio-mcp
    cd stellar-aio-mcp
    uv sync
    uv run --no-sync python -m pytest tests -q

The tests fake the API. They never reach Stellar and need no key.

## What is where

| Path | What it is |
| --- | --- |
| `stellar_aio/client.py` | The async client: one method per call of the API, the retries, the errors. |
| `stellar_aio_mcp/server.py` | The MCP server: the tools, what they hide, the previews and confirmations. |
| `stellar_aio_mcp/fields.py` | The check of a task's settings against the site's schema. |
| `stellar_aio_mcp/livecheck.py` | `stellar-aio-mcp-check`, the check against a real instance. |
| `tests/` | Tests of all four, against a faked API. |

## Running your copy in an MCP client

    claude mcp add stellar-dev -e STELLAR_ENV_FILE=/path/to/stellar.env -- uv run --directory /path/to/stellar-aio-mcp stellar-aio-mcp

[Setup](https://github.com/hobbes-x/stellar-aio-mcp/wiki/Setup) says what goes in the file.

## Before you propose a change

- The tests pass.
- For a change to how a task's settings are written, run the check with `--write` on one or two
  sites of an instance
  ([Check your own instance](https://github.com/hobbes-x/stellar-aio-mcp/wiki/Check-your-own-instance)).
  It makes stopped tasks in a scratch group and removes them.
- Neither the tests nor the check start a task. Keep it that way: a started task can spend
  money.
- An answer of a tool never shows the API key, a webhook, a password or a session. The tests
  hold examples of each; add one for a new tool.

The repository gets one commit for each release, and these pages are published with it. Report
a problem or propose a change at https://github.com/hobbes-x/stellar-aio-mcp/issues.
