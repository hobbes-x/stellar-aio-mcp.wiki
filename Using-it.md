Add the server to your MCP client first ([Setup](https://github.com/hobbes-x/stellar-aio-mcp/wiki/Setup)). Then ask in plain words: the model
picks the tools, and you approve each call unless you have allowed that tool.

## A first session

- "Which Stellar instances are online, and what is running?" (`list_instances`, then
  `list_task_groups` with `only_running`)
- "What did my Target group do in the last hour? Summarise the errors." (`group_log_summary`,
  `task_log`)
- "How many checkouts and declines today, by site?" (`orders_summary`, `list_orders`,
  `list_declines`)
- "Show me the fields a Target shipping task takes." (`site_schema`)
- "Make ten stopped Target shipping tasks in group X for TCIN 12345678, one per profile of my
  group Y, with proxy group Z. Do not start them." (`list_profile_groups`, `list_proxy_groups`,
  `create_tasks`) Then look at one in the app before the first start.
- "Add 12345678 to my tag group 'restocks'." (`add_tag_products`) Tasks that follow the group pick
  it up while they run.
- "Set the delay of every task in group X to 4000." (`list_tasks`, `edit_tasks`: up to 2,000
  tasks a call)
- "Start group X, tell me what the tasks say after ten seconds, and stop any that say
  'Corrupted Task Data'." (`start_tasks`, `group_statuses` with `wait_seconds`, `stop_tasks`)
- "Is a Shape harvester for Target running? If not, start one." (`list_harvesters`,
  `start_tasks`)

## Habits that keep it safe

- Create tasks stopped (they always are), read one back, and start one before you start a
  hundred.
- Say "do not start" when you only want tasks made. Nothing starts unless `start_tasks` or
  `restart_tasks` is called.
- Deleting and replacing show a preview first; read it before you confirm.
- Read Stellar's guide for a site before the first task of a new kind
  (https://guides.stellaraio.com/stellar): a mode can need an account, a signed-in session or a
  harvester that no schema mentions.

## The tools

**Read (change nothing):** `list_instances`, `list_task_groups`, `list_harvesters`, `list_tasks`,
`get_task`, `group_statuses`, `task_log`, `group_log_summary`, `site_schema`, `list_proxy_groups`,
`list_profile_groups`, `list_account_groups`, `list_tag_groups`, `tag_group_products`, `list_orders`,
`orders_summary`, `list_declines`, `list_backups`, `check_update`.

**Write:** `create_task_group`, `rename_task_group`, `create_tasks`, `edit_tasks`, `start_tasks`,
`stop_tasks`, `restart_tasks`, `create_tag_group`, `add_tag_products`, `create_backup`.

**Destructive:** `delete_task_group`, `delete_tasks`, `replace_tag_products`, `delete_tag_products`,
`clear_account_cookies`, `install_update`. Without `confirm=true` these only show what they would do.

`instance` is optional while exactly one instance is online. A group can be given by id, by exact
name, or as `Site/name` when several sites have a group of that name. Times are epoch milliseconds
or ISO 8601; without a zone they are read in your zone, and answers show times in your zone.

Starting or restarting tasks can check out and spend money. Your MCP client asks before each tool
call unless you have allowed that tool; allow the read tools freely and think before allowing the
rest.

[Setup](https://github.com/hobbes-x/stellar-aio-mcp/wiki/Setup) says which scope of the key each tool needs.

## Seeing what is running

The API says how many groups of an instance have running tasks, not which. So
`list_task_groups` with `only_running` reads the statuses of the groups, five at a time, until it
has found that many, and answers with those groups, how many tasks run in each and what they say
most often. When nothing runs it reads no statuses at all. One call reads at most 50 groups,
because the API allows 60 status reads a minute; when groups are left it says how many and how to
go on.
`group_statuses` can wait up to 30 seconds before it reads (`wait_seconds`): a model cannot wait
between two calls, and right after a start the tasks say little. For a task that is using an
account it names the account (`account`: id, name, email, group), which is the only place where
the account of a task made without one shows. A status can also carry `cartEvents`,
`checkoutEvents` and `declineEvents`. The API's description does not list them; two of the names
were seen on the status of a running task, and what they hold was not recorded, so they are
passed on as the API gives them.

`task_log` gives the log lines of one task, newest first. `group_log_summary` gives the most
frequent lines of a whole group between two moments: what the group is stuck on, without
reading every task.

## Profiles, accounts and proxy groups

An instance can hold thousands of profiles and accounts, and the API returns them all at once:
megabytes, more than a model can read. So `list_profile_groups` and `list_account_groups` answer
with the groups and their counts, and with one group a page at a time when you name it (`group`,
`limit`, `offset`); `q` finds a profile by name or an account by name or email, in one group or in
all. Each profile comes with `ref` (`<groupId>:<profileId>`), which is what `create_tasks` takes.

`list_proxy_groups` gives ids and names. A task takes a proxy group by either.

## Making tasks

1. Ask for the fields first. `site_schema()` names the sites of the instance, `site_schema(site)`
   the modes of a site, and `site_schema(site, mode)` every field of a mode: its name, its type,
   whether it is required, its choices, and `sendAs`, which says how to write its value.
2. `create_tasks` makes the tasks, always stopped. It takes a group, a mode, the settings
   (`details`) and what the tasks run with: profiles (`profile_ids`, each a `ref` from
   `list_profile_groups`), accounts (`account_ids`, from `list_account_groups`) and proxy groups
   by id or name (`monitor_set_id`, `checkout_set_id`, `queue_set_id`). One task is made per
   profile, times `copies`; with accounts, one per account.
3. Read the answer. `notes` lists every value that was put in another form or filled in. A
   refusal names every problem at once, and nothing is sent when anything is refused.
   [How settings are checked](https://github.com/hobbes-x/stellar-aio-mcp/wiki/How-settings-are-checked) has the rules.
4. Look at one of the new tasks in the app, or with `get_task`, before the first start.

## Changing tasks

`edit_tasks` applies one change to one task or to many, up to 2,000 a call, in one group or in
several. `details` is merged into each task's settings, `clear_details` takes settings out, and
the profile and the proxy groups are changed the same way. The change is checked like the
settings of a new task. A running task picks up only the fields its schema marks
`liveEditable`; the rest applies at its next start.

## Starting and stopping

`start_tasks`, `stop_tasks` and `restart_tasks` take a whole group, some tasks of a group, or up
to 10 tasks by id. A start can be staggered (`stagger_batch_size` with `stagger_delay_ms`: ten
tasks every 2,500 ms, say). It returns as soon as the app has taken the command, so follow it
with `group_statuses` and `wait_seconds=10`, and read what the tasks say. Start one task of a
new kind before you start a hundred.

A start or a restart of tasks of a site that uses Shape harvesters (Target, Bandai, SportChekCa)
also says, under `hints`, when no harvester for that site is running. The tasks are started all
the same. [Harvesters](https://github.com/hobbes-x/stellar-aio-mcp/wiki/Harvesters) says what the look costs.

## Tag groups

A tag group is a list of products that tasks share. `create_tag_group` makes one, for one site
or, with no site given, for every site. `add_tag_products` adds products, `tag_group_products`
lists them, and `delete_tag_products` and `replace_tag_products` take them out after a preview.
A product needs `sku`; `title`, `maxPrice`, `offerId` and `qty` are optional, and the app keeps
only the ones the site of the group uses. That the app keeps a product's `maxPrice` does not
show that a task uses it: whether a task that follows the group honours the limit was not
tested. The API cannot rename or delete a tag group: that is done in the app.

## Checkouts and declines

`orders_summary` gives the totals: checkouts overall and today, the amount spent, by site, and
declines. `list_orders` gives the checkouts and `list_declines` the declined payments, newest
first; both take `since` and `before`, and `cursor` for older ones.

## Backups and updates

`list_backups` shows the backups kept on the app's computer. `create_backup` makes one now; the
app accepts one a minute and removes its oldest ones beyond the number it keeps. The API cannot
restore or delete a backup. `check_update` makes the app look for updates and installs nothing.
`install_update` installs them after a preview, and the instance restarts.

An update through the API takes these steps:

1. Stop the running tasks with `stop_tasks`. The install is refused while tasks run.
   `install_update` without `confirm` names the groups that have running tasks. `force=true`
   stops them instead; they come back after the restart only if the app's setting Auto-Start
   Tasks on Restart says so, and tasks stopped by a forced install were seen to stay stopped.
2. Close the captcha harvesters in the app (Close All Harvesters). They are not in the API, and
   they stayed open while an install waited.
3. `install_update` with `confirm=true`. It watches the update state for up to 30 seconds and
   says `installedNow` only when the instance reports the new versions.
4. If it is not installed by then, read `check_update`. "ready" means downloaded and not
   installed: the app installs it at a click on Install & Restart in its window, or when it is
   quit and opened again. The API can do neither.
5. Once the instance is back on the new version, start the tasks you want again.

Trust `check_update` over `updateAvailable` in `list_instances`, which was seen to stay true
after an install.

## Harvesters

Shape harvesters are listed with `list_harvesters`, and started, stopped and changed with the
task tools. [Harvesters](https://github.com/hobbes-x/stellar-aio-mcp/wiki/Harvesters) has the details.

## Good to know

- Limits per key per minute: 300 reads, 60 writes (start, stop and restart count), 60 status
  snapshots. The client waits and retries when the API says how long.
- Every write carries an `Idempotency-Key`, so a retry cannot run a change twice.
- An argument a tool does not have is refused, and the answer names the tool's arguments. The MCP
  SDK would drop it without a word, and the caller would believe a filter or a setting was applied.
- After `instance_timeout` on a write nothing is retried: the change may have gone through. Read the
  state first.
- A wrongly shaped task can be created and then stop at once with "Start Failed - Corrupted Task
  Data", so check `group_statuses` after the first start of a new kind of task.
- A task can follow a tag group instead of fixed products: give `"tag:<tag group name or id>"` in its
  `tags` field and `create_tasks` writes the reference the app uses. Such a task picks up products
  added to the group while it runs, and stops at start ("No Tags Found!") while the group is empty.
- An empty account field is not always guest checkout. For some sites the app then looks for a
  saved account whose email is the profile's email and uses it; once the task runs,
  `group_statuses` says which account that is. For some a mode needs an account whatever the
  schema says (eleven modes whose schema calls the account optional stopped at once with
  "Account Not Found" when started without one). Stellar's own guide has a page per
  site that says what each mode does and needs (https://guides.stellaraio.com/stellar): read it
  before starting a kind of task for the first time.
- A task that checks out uses its profile from the moment it starts, not from the moment it finds
  stock. Seen with a product that does not exist: one mode (Crunchyroll `normal`) sent the
  profile's card to be verified within two seconds of its start, one (Walmart `checkout`) began to
  sign in with the profile's email, and others sent the profile's email and address to a new cart.
  Give a task a profile you are willing to have used that way.
- A profile the schema marks optional can still be needed: some modes crash at their start
  without one ("Crashed - Restart Task"), and some are refused when created. Give a profile
  unless you know the mode runs without.
- A start or end time on a task does not start it. The task has to be started; it then waits
  ("Starting at:" with the day and the time) and stops at its end time ("Stopped (End Time
  Exceeded)"). It is written as the app writes it, a weekday and a time with the hour in two
  digits: `["Tuesday 09:05:00 AM"]`, in the time of the computer the app runs on. The app
  ignores `9:05:00 AM` without a word, so the connector writes two digits whatever it is given.
- "Use Bulk CSV List" in the app's form is `csv_list` on `create_tasks`: one task per line. It is
  not a setting, and no task holds it.
