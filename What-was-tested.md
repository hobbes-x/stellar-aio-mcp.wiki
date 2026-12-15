Everything here was done against one instance: Stellar 4.1.1 on Windows, and later the same
instance restored from a backup on macOS; a US-English computer, one account's sites and
settings. Another version of the app, another language or another site may behave differently.
[Check your own instance](https://github.com/hobbes-x/stellar-aio-mcp/wiki/Check-your-own-instance) says how to run the same check yourself.

## In short

| What | Result |
| --- | --- |
| Creating, reading, editing and deleting a stopped task | Every mode of every site, on Windows and on macOS: 219 of 222 modes created (the other three need an account the instance did not have), every value read back as sent, 217 edits held. |
| The same settings as the app's own form stores | 256 tasks made in the app were copied through the connector: 1,121 of 1,128 settings stored exactly alike. |
| Starting and stopping | 210 of the 222 modes were started and stopped: 200 with products that do not exist, and 10 that make an account, reset a password or sign up to a newsletter, run for real. None said "Corrupted Task Data" once a list of discount codes was written in the app's form; none ran on after its stop. |
| A purchase | One Target task made and started through the connector: declined once, then an order. |
| A sign-in and a draw | One Target task signed in with an emailed code and entered a draw. |
| Shape harvesters | Listed, started, stopped, changed, one more made inside an existing group, deleted. |
| Not started | 12 modes: 7 that make an account, 2 that reset a password, and 3 that need an account the instance did not have. |
| An update | One install through the API, with `force` while tasks ran (macOS): downloaded, then stayed "ready" until the app was quit and opened again (In full). |
| Not tested | Captcha harvesters. `clear_account_cookies` beyond its preview. An install with no task running and the captcha harvesters closed. Whether a task uses the price limit of a product in a tag group. A Target `login` task that signs in. Other versions of the app, other languages. |

## In full

Through the server itself, over stdio, the way a model calls it. Everything below was done with
the app on Windows unless it says macOS:

- **Every mode of every site** (222 modes of 79 sites at the time): a task was created stopped,
  read back, edited, read back again and deleted. 219 were created (the other three need an
  account, and the instance had none for their site); all 1,703 field values came back as sent (a
  password comes back as `<hidden>`); all 217 edits held (two modes have no setting of the kind
  the check edits).
- **The same on macOS:** the instance was later restored from a backup on a Mac (the same app
  version, a newer engine). Its schema was the same, 222 modes of 79 sites, with one field more.
  The [check](https://github.com/hobbes-x/stellar-aio-mcp/wiki/Check-your-own-instance) was run there with its write pass on every
  site: 34 checks, none failed; the same 219 modes were created, all 1,709 values came back as
  sent and all 217 edits held.
- **Against tasks made in the app:** for 24 modes in use on the instance, the settings of up to
  25 tasks made in the app itself were given to `create_tasks` the way a caller writes them
  (texts, numbers, lists of texts), and the stopped task the connector made was compared with the
  app-made one, setting by setting. 256 tasks were copied, and 1,121 of 1,128 settings were stored
  exactly as the app's form had stored them. Six of the seven others are a price limit on a task
  that only watches: the form hides it there, the API drops it, and the connector says so in
  `notes`. The seventh is a reference to a tag group, with which the app's form also stores three
  keys of its own select control (`groupSize`, `isDisabled`, `isGroupHeader`); a task holding the
  connector's shorter form was seen to follow its tag group. Five tasks could not be copied: four
  hold a choice their mode no longer offers, one lacks a setting its mode now requires.
- **One change to many tasks made in the app:** one setting (the OTP input) was changed on about
  two thousand tasks of several modes with `edit_tasks`, a handful first and then 250 a call.
  Every task was read back: the setting had changed, the app had set its own IMAP session beside
  it, and every other setting was as before. Most of them were of a mode the schema no longer
  lists.
- **A start time and an end time:** six tasks that only watch a product, alike but for the time,
  were started a few minutes before a moment, written once with a one-digit hour and once with
  two. Only the two-digit form was honoured
  ([How settings are checked](https://github.com/hobbes-x/stellar-aio-mcp/wiki/How-settings-are-checked)); each task held afterwards exactly what was
  sent. Repeated on macOS, the one-digit form written straight through the API because the
  connector now pads it: the same result, task for task.
- **The tools**: 98 checks over 29 of the 34 tools: the shape of every answer, that no answer
  holds a webhook, a password, a cookie or a card, that no answer is larger than a model can read,
  paging, names in place of ids, tasks made per profile, per account and in copies, proxy groups,
  every preview of a deleting tool, and each refusal named in
  [How settings are checked](https://github.com/hobbes-x/stellar-aio-mcp/wiki/How-settings-are-checked). Then 14 more on three running
  tasks: `start_tasks`, `stop_tasks` and `restart_tasks` by group and by task id, a staggered
  start, `group_statuses`, `task_log` and `group_log_summary`. `create_backup` was run once: it
  made a backup, and the app removed its oldest one. `create_tag_group` was run once too
  (below). That made all 34 there were then; `list_harvesters` came later and is covered below.
- **What is running:** on an instance with about 45 task groups, one of them running,
  `list_task_groups` with `only_running` named that group and how many of its tasks ran after
  reading ten groups, in four seconds. The statuses of every group, read one by one straight
  from the API, gave the same group and the same number. With no early stop (every group read)
  the search took sixteen seconds. A status read with `wait_seconds=5` answered after five and a
  half seconds. Nothing was started for this.
- **Kinds of field read from tasks made for the purpose:** seven tasks were made in the app with
  the settings no earlier task had: start and end times, a reservation's dates, a cart scheduler,
  ticked boxes with a text, and a CSV list of one line and of two. Each was then copied through
  `create_tasks`, its settings written loosely the way a caller might (`"tuesday 12:00 am"`, a
  moment as ISO 8601, numbers as text, choices in lower case). 40 of 41 settings were stored
  exactly as the app's form had stored them (a store password, which the connector hides, was
  not compared). The other is a product in a `tags` list: the app's
  form wrote it without the key `__isNew__` this time, and the connector writes that key (the
  form writes both, and a task holding the connector's form was seen to start).
- **A CSV list:** two lines given as `csv_list` made two tasks holding the same settings as the
  two the app's own form made from those lines. Seen besides: the API does not use the name
  column (the form names the task with it); a column whose field the form hides for the other
  settings is dropped; a price limit from a line is stored as text; and for a mode that has no
  CSV list the API makes one identical task per line, which is why the connector refuses that.
- **Starting tasks that only watch:** one task per mode that only watches a product (45 modes of
  43 sites; no profile, no account, a product that does not exist, a proxy group on each) was
  started with `start_tasks`, read with `group_statuses` for a few seconds, stopped with
  `stop_tasks` and its log read with `task_log`. This was done twice: with the required settings
  only, and with every optional setting of a verified kind filled in and its switches on. Both
  times 44 started and gave the app's ordinary statuses ("Product Not Found", "Monitoring", "Out
  of Stock"); none said "Start Failed - Corrupted Task Data"; none was running after its stop.
  One was not created: it needs a date, a kind of field whose form was not known then.
- **Starting tasks that check out:** one task per mode that checks out (90 modes of 70 sites; a
  profile, a proxy group, no account, a product that does not exist, every optional setting of a
  verified kind filled in, switches off except guest mode) was started and stopped the same way,
  the stop sent 4 to 9 seconds after the start. 88 started; two need an account and the instance
  had none for their site. None was running after its stop, and the instance recorded no order
  and no decline. 60 went to work (looked for the product, passed antibot checks, tried the cart,
  reported no stock); 12 stopped at once for want of an account or a session; 8 said the made-up product was
  the wrong kind of input; 4 that the profile's country is not served; 3 that the module is
  disabled. One said "Start Failed - Corrupted Task Data": its list of discount codes had been
  stored as plain text. The connector now writes such a list in the app's form, and the same
  task then started.
- **None of those tasks reached checkout.** The product did not exist and every task was stopped
  within seconds, so nothing was bought. Settings the app uses only at checkout (a discount
  code, a payment method, a gift card, a shipping or pickup choice) were stored and accepted at
  the start, and never used. A start does read some of them (the plain-text discount list above
  was refused at the start); whether it reads all of them is not known. What these tests show
  is that the app takes each task as one it can run, and that it stops when told.
- **One task went through checkout: declined once, then an order** (macOS). A Target `shipping`
  task made through the connector for a product that exists (quantity 1, a profile whose account
  was signed in, no account named) was started with `start_tasks` while two Shape harvesters
  ran. In 18 seconds it checked the sign-in, the cart and the shipping address, found the
  product, waited twelve seconds for Shape cookies, put the product in the cart, submitted the
  checkout and stopped by itself with "Payment Declined": the card of that profile was refused.
  No order was made. `list_declines` showed the decline with the product's title, the mode and
  the quantity, and the orders were as before. The task was then given another profile in the
  app and started with `start_tasks` again. Three seconds later its status named the account
  the app had taken, and in 38 seconds it went through "Submitting Shipping", "Adding to Cart",
  "Submitting Payment", "Submitting Checkout", "Waiting 25s" and "Checking Order" to "Checked
  Out!". `list_orders` showed the order with the product's title, the price and the quantity
  (the order number and the product id of that row were empty), and `orders_summary` counted
  it. So a task made and started through the connector has placed an order.
- **A sign-in the site refused** (macOS): a copy of that task whose profile matched an account
  with no saved session had to sign in. With the same two harvesters running it said "Shape
  Ban (Init OTP Login)" again and again ("retrying in 2s", later "in 8s") for as long as it
  ran, in two runs, and the connector's hint for that came with the first status. Five minutes
  later the same two harvesters served the checkout above, which needed no sign-in.
- **A task of a mode the schema no longer lists, started:** one such task was started by id and
  stopped a second later. `start_tasks` answered with a plain success; the task's status was
  "Invalid Mode" (type `ERROR`, not running), and its log held three lines: "Starting", "Invalid
  Mode", "Stopped". Whether such a task runs again once its mode is changed was not tried.
- **Starting the rest:** 68 more modes were started the same way, with a product, an address or
  an event that does not exist, no account where the mode allows none, and a stop after 8
  seconds: the 33 that watch with a profile, and 35 that enter a draw, a raffle or a queue,
  request an invite, or act on an account or an order. All were created and started; none said
  "Corrupted Task Data"; none was running after its stop. Most ended at once ("Account Not
  Found", "Invalid Raffle URL", "product not found"). One thing the schema does not say came
  out: two watch modes whose profile is marked optional say "Crashed - Restart Task" without one
  and run with one. Two things it does say were confirmed: one raffle mode is refused by the app
  without a profile or an account (its `uiParams` say `requiredWithoutAccount`), and a date a
  mode marks as required is refused by the API when missing, with the field's name. (Versions
  up to 0.3.0 counted all three as things the schema does not say.)
- **Modes that make something real whatever the product is** (macOS): 10 of the 19 were run to
  their end, each as one task made, started, watched, stopped and deleted through the connector,
  with one profile and the password field left empty. Four made an account, which was then in
  the app's account list, and the newsletter sign-up succeeded. Two reset the password of a
  saved account with a code from its e-mail; the account then showed as signed in. Two ended by themselves because
  the site already had an account for each of the four profiles tried ("Account Already Exists",
  worded so that a flagged proxy or address can be the cause too). One waited four minutes for
  a code by e-mail that did not come, and was stopped. With `otpInput` set to AYCD a status can
  still read "Waiting for IMAP Code"; in one such task the code arrived and the account was made.
- **Not started:** 12 of the 222 modes: 7 that make an account, 2 that reset a password, and 3
  that need an account of a site the instance had none for. For these, the comparison with tasks made in the app is
  the only check there is: in a second, deeper run 274 tasks of seven such modes were copied,
  and all 758 settings were stored the same.
- **A site the list leaves out** (`ShapeV2`): the app makes no task group for it through the API,
  so both its modes were created stopped inside an existing group of that site, read back, edited
  and deleted; wrong names and choices were refused. A mode the schema no longer lists cannot be
  made at all; the change to the tasks of one (above) was sent before the connector checked
  such changes, and the check itself is covered by the connector's own tests and by refusals
  tried against those tasks, which send nothing.
- **A tag group made through the API:** `create_tag_group` without a site made a group for every
  site. It was listed with no products, found by its name, took a product and gave it up again.
  Of that product's optional fields it kept the title and the price limit; the quantity and the
  offer id came back empty. The API cannot delete a tag group, so it was removed in the app.
- **A task that needs a harvester:** one Target `draw` task was started with a profile whose
  account had no saved session, while no harvester ran. The app found the account by the
  profile, loaded the sign-in page and then said "Waiting for Shape Cookies (Init OTP Login)"
  until it was stopped three minutes later. Asked for the statuses of that group meanwhile,
  the connector added its hint about a Shape harvester.
- **Shape harvesters, through the task tools** (macOS): the instance held ten Shape harvesters
  made in the app: ten task groups of the site `ShapeV2`, one task each. `list_harvesters`
  listed them in five seconds with their sites (nine for Target, one for another site),
  browsers, cookies per task and whether they ran. Two ran, and their logs showed them serving
  the task that went through checkout ("Generating ATC Header"). A stopped one was started
  with `start_tasks`: it said "Starting" and, seven seconds later, "Sufficient cookies
  available, waiting..."; it was listed under `only_running`, and `stop_tasks` stopped it. One
  more harvester task was made inside its group with `create_tasks`, started, stopped, changed
  with `edit_tasks` (browser, cookies per task, proxy group: all three were stored) and
  deleted. `create_task_group` for that site was refused by the app (`Unknown site`). One
  harvester held a browser the schema's choices do not name, chosen in the macOS app; to set
  such a value, pass `strict=false`. (Read again after an engine update, the schema's choices
  named that browser.) Not looked at: whether the app's Harvesters tab shows a
  harvester task made through the API, and captcha harvesters. The API gives no count of a
  harvester's cookies and has no call to clear them.
- **The look at the harvesters after a start** (macOS; `start_tasks` and `restart_tasks` say
  under `hints` when no Shape harvester for the site of the tasks is running): only its reading
  part was run against the instance, and nothing was started for it. The schemas of the two
  harvester sites named the sites a harvester can be made for: Target and Bandai in one, Target
  and SportchekCa in the other. With no harvester running, the ten harvester groups were read
  in under five seconds and the answer was that none runs for Target; for a site no harvester
  can be made for, nothing was read. A start followed by the look was run against a mocked
  API only (the connector's own tests), and so was the case of a harvester that runs.
- **Target's `login` mode:** started once, among "the rest" above, with a profile and no
  account named. It said "Account Not Found" at once. Its schema takes an account, the OTP
  input, a delay, a start and an end time, and two switches without a description
  (`addAddress`, `addPayment`). A `login` task that signs an account in was not run.
  Stellar's guide says that a login task alone does not make a harvester produce cookies, and
  advises starting a shipping or pickup task first
  ([Harvesters](https://github.com/hobbes-x/stellar-aio-mcp/wiki/Harvesters)).
- **A task that signed in and entered a draw:** the same kind of task (a Target `draw` task made
  through the connector with a profile, no account and the OTP input `AYCD`) was started in the
  app while a Shape harvester ran. The app found the account by the profile, waited a minute for
  Shape cookies, asked for the emailed code and had it 36 seconds later, signed in and entered
  the draw ("Entered Future Drawings!"): under two minutes from start to entry. This was on
  macOS. On Windows, shortly before, every sign-in of that task had ended in "Shape Ban"; the
  task was the same, the computer and its harvester were not. It is the one task so far that
  did what it was made for on a real site.
- **Run only as far as its preview:** `clear_account_cookies`.
- **An update through the API** (macOS; app 4.1.1 to 4.1.2, engine 9.1.19 to 9.1.22): sent with
  `force=true` while hundreds of tasks ran in one group. The tasks stopped, their logs ended, and
  the state went to "ready": both updates downloaded. Then nothing for an hour: no error, no
  restart, the old versions, and a second install call changed nothing. The app's main window
  had closed; its captcha harvester windows stayed open, showed "Solving Captcha", and reopened
  when closed, while every task group read as stopped. Quitting the app (Force Quit) and opening
  it again installed both updates. The stopped tasks were not started again. Stellar's guide says
  that after the download the app asks for a click on Install & Restart, which the API cannot
  give. Not tried: an install with no task running and the captcha harvesters closed, which is
  the order the wiki now gives (Using it).
- **A switch that one store has** (Shopify's "Add Membership?", `mattel-rlc-confirm`): a task
  made in the app with the box ticked holds a plain `true`, and the club in a field of its own.
  Copied through the connector, all eleven settings of that task were stored the same.
- **Another switch that one store has** (Shopify's "Use Rakuten?", `stanley-cashback-confirm`),
  checked the other way round (macOS): the app's form had offered it for none of the stores it
  listed, so a stopped task was made through the connector for the store the switch is named
  after, with a plain `true`. Opened in the app, the task showed the box ticked, and its
  setting read back as `true` afterwards. A task made in the app for another store held an
  empty text for it. So the switch is written as true or false, like the one above, and every
  kind of field in the schemas seen now has a verified form; `sendAs` says "not verified" only
  for a kind a later schema may bring. Not tried: a start with the switch on (Stellar's guide
  says Rakuten needs a token set in the app), and whether a `true` is kept on a task for
  another store, which is why the check that comes with the package leaves the switch out.
- **A pattern for a text** (Shopify's Price Check): the schema names one, and the API sends it
  empty, on Windows and on macOS, so no text could be checked against it
  ([How settings are checked](https://github.com/hobbes-x/stellar-aio-mcp/wiki/How-settings-are-checked)). The
  check of a pattern that arrives as text is covered by the connector's own tests only.
- **Keys of a status that the API's description does not list:** on the status of the Target
  task that went through checkout, read seconds after its start, `cartEvents` and
  `declineEvents` were seen, by name; what they held was not recorded. Fifteen statuses of
  stopped tasks read later held neither. `group_statuses` passes both on as the API gives
  them, when they hold anything, and `checkoutEvents` with them should it come (a name of the
  same pattern, in nothing that was recorded). One more such key was seen on three of those
  fifteen (`isWaitingForImap`); it is not passed on, like any other key the description does
  not list.
- **A tag product's price limit:** the app keeps `maxPrice` on a product of a tag group
  (above). Whether a task that follows the group honours it was not tested, for any site.
- **Left to the app:** an app-made task also holds a few settings its schema does not list
  (`cartSchedulerStart: 0` on every mode, an IMAP session beside an OTP choice). The connector
  does not write them, and the tasks it made started all the same.
