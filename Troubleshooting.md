What the connector, the API and the tasks say when something is not right, and what to do
about it. The statuses that have to do with Shape cookies are in
[Harvesters](https://github.com/hobbes-x/stellar-aio-mcp/wiki/Harvesters).

## The tools do not show up

- Restart the MCP client after adding the server. In Claude Code, `claude mcp list` says whether
  `stellar` is connected.
- If the client cannot find `uvx`, give the full path as the command; `which uvx` prints it. An
  app started from the desktop does not always have the path your shell has.
- The first start fetches the package, which can take some seconds.

## The connector answers, but cannot reach an app

| The answer says | What it means | What to do |
| --- | --- | --- |
| "No Stellar key configured" | None of `STELLAR_API_KEY`, `STELLAR_ENV_FILE` and `STELLAR_API_KEY_REF` reached the server. | Set one in the client's configuration ([Setup](https://github.com/hobbes-x/stellar-aio-mcp/wiki/Setup)) and restart the client. |
| "Could not read STELLAR_ENV_FILE" | The file is not there or cannot be read. The answer names the kind of error only, never what is in the file. | Check the path and who may read the file. |
| "Could not read the Stellar key from 1Password" | The 1Password CLI is missing or not signed in, or the reference is wrong. | See that `op whoami` answers, and check the reference. |
| "No instance is online with Allow Public API on" | No app is open, or the switch is off. | Open Stellar and turn on Allow Public API (Settings, Account, Public API). |
| "Instance '...' is not online" | That app is closed or signed out. The answer lists the ones that are online. | Open it, or name another. |
| "Instance '...' is online but Allow Public API is off there" | The app is open and the switch is off. | Turn it on in that app. |
| "... instances are online; say which one with `instance`" | Several apps are open and the call named none. | Name one by its id, or by a name set in `STELLAR_INSTANCES`. |

## Errors of the API

The API answers an error with a code, and the connector adds what it means.

| Code | What it means | What to do |
| --- | --- | --- |
| `unauthorized` | The key is missing, malformed or was removed in the app. | Make a new key and put it in the configuration. |
| `missing_scope` | The key lacks the scope the call needs. | Make a key with that scope. [Setup](https://github.com/hobbes-x/stellar-aio-mcp/wiki/Setup) says which tool needs which. |
| `api_disabled` | Allow Public API is off on that instance. | Turn it on (Settings, Account, Public API). |
| `not_found` | No such online instance, group, task or site. A closed app is not listed. | Check the name or the id, and that the app is open. |
| `instance_offline` | The app went offline during the request. | Read the state once it is back. |
| `instance_timeout` | The app did not answer in time. A write may have gone through all the same. | Read the state before trying again. The connector repeats no write after this. |
| `instance_failed` | The app could not complete the request. | Read the state, then try again. |
| `instance_rejected` | The app refused the change, and the message is its reason: `Unknown site`, `Unknown mode`, a profile that is missing. | Change what the message names. |
| `bad_request` | A parameter or the body is wrong. The message names the field. | Change what the message names. |
| `rate_limited` | More than the key may send in a minute: 300 reads, 60 writes, 60 status reads. | The connector waits and tries again when the API says how long. Otherwise wait a minute. |
| `unavailable` | Too many requests in flight at Stellar. | Try again shortly. |
| `request_in_progress` | The same request is still running. | Wait for it. |
| `network` | The API could not be reached from your computer. | Check the connection. |

## The connector refuses a call

Nothing is sent when a call is refused, and the answer says what to change.

| The answer says | Why |
| --- | --- |
| "... has no argument ..." | The tool has no argument of that name, and the answer names the ones it has. The MCP SDK would drop it without a word, and a filter or a setting would seem to have been applied. |
| A field name, a choice or a mode is not known | A task's settings are looked up in the site's schema before anything is sent ([How settings are checked](https://github.com/hobbes-x/stellar-aio-mcp/wiki/How-settings-are-checked)). The answer names the nearest field or lists the choices. For an app that is newer than its schema, or for a choice the app offers and its schema does not list, `strict=false` sends them as given, and `notes` names what went out unchecked. |
| "No such profile on the instance", "No such account on the instance" | The API would store any id, and the task would start without what was meant. Take the id from `list_profile_groups` or `list_account_groups`. |
| "... task groups are named '...'" | Several groups have that name. Give the id, or `Site/name`. |
| "More than 10 tasks: also give their group" | Tasks given by id alone are started ten at most a call. With their group they go in one request. |
| A preview with `confirm_required` | A destructive tool shows what it would do. Call it again with `confirm=true`. |

## What a task says

| Status | What it means | What to do |
| --- | --- | --- |
| "Start Failed - Corrupted Task Data" | A setting is stored in a form the app cannot run. Seen: a list of discount codes stored as plain text. | Make the task with `create_tasks`, which writes the app's form. After `strict=false`, or for a field whose `sendAs` says "not verified", compare with a task made in the app (`get_task`). |
| "Invalid Mode" | The task is of a mode the site no longer has (the app keeps such tasks). The start is taken without an error, and the task does not run. | `site_schema(site)` lists the modes the site has now. `group_statuses` says so under `hints`. |
| "Account Not Found" | The mode needs an account and the app found none: the task names none, and no saved account has the profile's email. | Name an account (`account_ids`), or add one in the app for that email. |
| "No Tags Found!" | The task follows a tag group, and the group is empty. | Add a product to the group, then start the task. |
| "Crashed - Restart Task" | Seen on modes that were started without a profile although their schema marks it optional. | Give the task a profile. |
| "Starting at: ..." | The task has a start time and waits for it. | Nothing. |
| "Stopped (End Time Exceeded)" | The task's end time has passed. | Nothing. |
| It starts at once although it has a start time | The time is stored in a form the app ignores without a word, such as `9:05:00 AM` with an hour of one digit. | Set the time through the connector, which writes two digits. |
| It does not start at its start time | A start time does not start a task. | Start the task; it then waits for its time. |
| "Payment Declined" | The card was refused. | `list_declines` shows the decline with the product and the mode. |
| "Waiting for Shape Cookies", "Shape Ban" | The task needs a Shape harvester, or the site refuses its cookies. | See [Harvesters](https://github.com/hobbes-x/stellar-aio-mcp/wiki/Harvesters). |
| "Product Not Found", "Monitoring", "Out of Stock" | The app's ordinary statuses of a task that watches. | Nothing. |

Stellar's own guide has a page per site that says what each mode does and needs:
https://guides.stellaraio.com/stellar

## It looks wrong, and is not

- **An instance is not in the list.** A closed app is not listed.
- **An update stays "ready"** (`check_update`). It has been downloaded and is not installed: the
  app installs it when someone clicks Install & Restart, or when it starts again. Seen on macOS:
  the main window was gone, only captcha harvester windows showed, and closed ones reopened.
  Quitting the app (Force Quit) and opening it again installed the update. Then start the tasks
  you want again.
- **A task has no status.** Tasks that have not run since the app started have none, and
  `group_statuses` leaves them out.
- **A start came back with `hints`.** The tasks were started. The hint says that no Shape
  harvester for their site was running when the connector looked, or that it could not find
  out; do not send the start again because of it.
  [Harvesters](https://github.com/hobbes-x/stellar-aio-mcp/wiki/Harvesters) says what to do.
- **`list_task_groups` with `only_running` says groups are left.** One call reads at most 50
  groups, because the API allows 60 status reads a minute. The answer gives the `after` to go on
  with.
- **A password reads `<hidden>`.** The connector hides passwords and sessions kept in a task's
  settings.
- **A product of a tag group lost its quantity.** The app keeps only the product fields the site
  of the group uses: a group for Target keeps the title and the price limit.
- **An order has no order number.** Seen once: the row of a real order came with its title, its
  price and its quantity, and with an empty order number and product id.
- **A tag group cannot be renamed or deleted.** The API has no call for either; it is done in
  the app.
- **An old backup is gone.** When a backup is made, the app removes its oldest ones beyond the
  number it keeps.
- **A task without an account signed in.** For some sites the app takes a saved account whose
  email is the profile's email. `group_statuses` says which account a running task is using.

## Reporting a problem

Open an issue at https://github.com/hobbes-x/stellar-aio-mcp/issues. Say the version of the
connector and of the app, the operating system, the tool call and the answer. Leave the API key
out, and take emails, names and addresses out of what you paste.
