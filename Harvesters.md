Some sites need a harvester: a Shape harvester (Stellar's guide names Target, Bandai and
SportChekCa, and those are the three sites the app's own schemas let a harvester be made for) or
a captcha harvester. [Stellar's guide](https://guides.stellaraio.com/stellar)
has a page per site that says which modes need one.

## Shape harvesters are tasks

The API has no call for harvesters, and needs none for the Shape ones: each Shape harvester of
the app's Harvesters tab is a task group of the site `ShapeV2` that holds one task. The app's
list of sites leaves that site out, which is why it is easy to miss. `list_harvesters` puts them
in one answer: for each its task and group, the site it makes cookies for, its browser, cookies
per task and proxy group, whether it runs and what it says. The task tools then work on a
harvester as on any task: `start_tasks` and `stop_tasks`, `edit_tasks` for its browser, cookies
per task or proxy group (`site_schema("ShapeV2", mode)` names the fields), `task_log`,
`create_tasks` for one more harvester inside an existing harvester group, `delete_tasks`. Only
a new harvester group has to be made in the app. Captcha harvesters are not in the API.

The API's description names no harvester, and paths such as `/harvesters` answer `not_found`.
Versions 0.2.0 and earlier of this connector therefore said that the API could neither see nor
start a harvester. That was wrong.

## Before tasks that sign in or check out

1. Ask "Is a Shape harvester for Target running?" (`list_harvesters`).
2. If none runs, start one with `start_tasks`; the list gives its task id. A started harvester
   says "Starting" and, some seconds later, "Sufficient cookies available, waiting...".
3. Start the tasks, then read `group_statuses`.

`start_tasks` and `restart_tasks` look for you as well, after the fact. When the tasks are of a
site a Shape harvester can be made for and none for it is running, they are started all the same
and the answer says so under `hints`; a start is never held back or refused for it. The look
costs one status read for each harvester group, and the API allows 60 a minute, so it is kept
small: nothing is read for any other site, reading stops at the first harvester found running
for the site, a harvester seen running is not read again for a minute, and the look spends at
most 30 status reads a minute and fifteen seconds. When it cannot find out, the hint says that
instead. An answer without `hints` is no promise of cookies: `group_statuses` says what the
tasks wait for.

Target has a mode of its own that signs an account in (`login`). Stellar's guide says that a
login task alone does not make a harvester produce cookies: it advises starting a shipping or
pickup task first, letting the harvester make a few cookies, and signing one account in after
that. Through the connector a `login` task was started once, with a profile and no account
named, and said "Account Not Found" at once; one that signs in was not run.

## What the tasks say

| A task says | What it means | What to do |
| --- | --- | --- |
| "Waiting for Shape Cookies", for some seconds | The harvester is making cookies. Twelve seconds were seen. | Nothing. |
| "Waiting for Shape Cookies", without end | No harvester for that site is running. The task does not fail, it waits. | Start a harvester. |
| "Shape Ban", again and again | The site refuses the cookies the task got. | Stop the task. Change the harvester's browser or proxy group (`edit_tasks`), or the task's proxy group. |

`group_statuses`, and `list_task_groups` with `only_running`, say both under `hints`.

A sign-in can be refused where a checkout is not. Seen once: with two harvesters running, a
task that had to sign in said "Shape Ban" for as long as it ran, and five minutes later a task
whose account had a saved session checked out with the same two harvesters. `list_account_groups`
says which accounts have a saved session (`hasCookies`).

## Changing a harvester

`site_schema("ShapeV2", mode)` names the fields of a harvester task, among them the site it
makes cookies for (`siteName`), its browser (`shapeBrowser`), cookies per task
(`cookiesPerTask`), a start and an end time, and its proxy group. `edit_tasks` changes them,
`create_tasks` makes one more harvester inside an existing harvester group, and `delete_tasks`
removes one. A browser the schema's choices do not name (one chosen in the macOS app was seen)
is set with `strict=false`: the refusal lists the choices and says so, and with `strict=false`
the answer's `notes` names the value that went out unchecked. Which browsers the schema names
depends on the app: read again after an engine update, it named the one that had been missing.

## What the API does not give

- A new harvester group: `create_task_group` for `ShapeV2` is refused by the app (`Unknown
  site`). Make the harvester in the app's Harvesters tab; after that it is a group the task
  tools work on.
- The number of cookies a harvester holds, and a call to clear them.
- Captcha harvesters. They were not found in the API: open those in the app.

Not looked at: whether the app's Harvesters tab shows a harvester task made through the API.
[What was tested](https://github.com/hobbes-x/stellar-aio-mcp/wiki/What-was-tested) has what was run and seen.
