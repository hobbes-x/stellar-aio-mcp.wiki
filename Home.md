`stellar-aio-mcp` is an unofficial [MCP](https://modelcontextprotocol.io) server and async Python
client for the [Stellar AIO Public API](https://api.stellaraio.com/v1/openapi.json). It lets an
MCP client such as Claude read and control your Stellar desktop apps: tasks, statuses and logs,
Shape harvesters, tag groups, checkouts, backups and updates. It is not affiliated with or
endorsed by Stellar AIO.

**It can start tasks, and a started task can spend money.** Read
[Setup](https://github.com/hobbes-x/stellar-aio-mcp/wiki/Setup) and the habits in
[Using it](https://github.com/hobbes-x/stellar-aio-mcp/wiki/Using-it) before the first start.

## Where to go

| If you want to | Read |
| --- | --- |
| Install it and connect it to your app | [Setup](https://github.com/hobbes-x/stellar-aio-mcp/wiki/Setup) |
| Know what to ask, and which tool does what | [Using it](https://github.com/hobbes-x/stellar-aio-mcp/wiki/Using-it) |
| Run tasks on a site that needs a harvester, such as Target | [Harvesters](https://github.com/hobbes-x/stellar-aio-mcp/wiki/Harvesters) |
| Understand why a setting of a task was refused or changed | [How settings are checked](https://github.com/hobbes-x/stellar-aio-mcp/wiki/How-settings-are-checked) |
| Find out what an error or a task's status means | [Troubleshooting](https://github.com/hobbes-x/stellar-aio-mcp/wiki/Troubleshooting) |
| See what was run against a real app, and what was not | [What was tested](https://github.com/hobbes-x/stellar-aio-mcp/wiki/What-was-tested) |
| Try it against your own app before you rely on it | [Check your own instance](https://github.com/hobbes-x/stellar-aio-mcp/wiki/Check-your-own-instance) |
| Use the API from Python, without MCP | [Python client](https://github.com/hobbes-x/stellar-aio-mcp/wiki/Python-client) |
| Run the tests or a copy of your own | [Development](https://github.com/hobbes-x/stellar-aio-mcp/wiki/Development) |

## In one minute

1. In Stellar: Settings, Account, Public API. Create a key and turn on **Allow Public API**.
2. Add the server to your MCP client. Claude Code:

       claude mcp add stellar -e STELLAR_API_KEY=<your key> -- uvx stellar-aio-mcp

3. Ask: "Which Stellar instances are online, and what is running?"

[Setup](https://github.com/hobbes-x/stellar-aio-mcp/wiki/Setup) has every step.

## Elsewhere

- The code: https://github.com/hobbes-x/stellar-aio-mcp
- The package: https://pypi.org/project/stellar-aio-mcp/
- What changed from version to version: https://github.com/hobbes-x/stellar-aio-mcp/blob/main/CHANGELOG.md
- Stellar's own guide, with a page per site: https://guides.stellaraio.com/stellar

Licensed under Apache-2.0, with no warranty. What your tasks buy, enter or change is yours to
answer for.
