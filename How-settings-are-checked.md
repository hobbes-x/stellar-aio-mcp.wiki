The API stores almost anything it is given as a task's `details`. Tested against a real instance: a
misspelt field name is stored and the task ignores it; a choice that does not exist is stored; yes
or no given as the text `"false"` stays text; a start time given as text is dropped; a field the
app's own form would hide is dropped; a list of discount codes given as plain text is stored, and
the task then does not start. The task is created all the same, and nothing says that it will not
do what was meant.

So `create_tasks` and `edit_tasks` look every field up in the site's schema before anything is sent:

| What | What happens |
| --- | --- |
| A field name the mode does not have | Refused. The answer names the nearest field and lists them all. |
| A value of a `list` or `multilist` field that is not one of its choices | Refused, with the choices. Case does not matter. |
| A text that does not match the `pattern` of its field | Refused, with the schema's own message (`patternError`), when the schema gives the pattern as text. The one field seen with a pattern comes with an empty one: its text is sent, with a note (below). |
| A number given as text, yes or no given as text, a product id given as a number | Put in the form the app's own form stores (`3000`, `true`, `"12345678"`). |
| Something that cannot be what the field takes (`"soon"` for a number) | Refused. |
| An entry of a `tags` field (a product id, a discount code) | Written as the option object the app's form stores. The API does this for a product list only; any other list it stores as given, and the app does not start a task that holds one as plain text. |
| A start or end time, a date (`daytime`, `datetime`) | Must be in the form the app writes: `["Tuesday 12:00:00 AM"]`, `"12/31/2030 12:00:00 AM"`. Case and missing seconds are put right, a single text is put in a list, and the hour, and a date's month and day, are written in two digits. Any other form is refused: the API stores it, and the task then runs as if it had no time. |
| A moment (`time`, the cart scheduler) | Stored as epoch seconds, which is what the app writes. ISO 8601 text (in your zone when it names none) and epoch milliseconds are converted. |
| A ticked box with a text (`check-input`: a discount, a store password) | Stored as that text. |
| A CSV list given as a setting (`csvList`) | Refused: the app stores no such field. Give the lines as `csv_list`. For a mode that has no CSV list `csv_list` is refused too: the API would make one identical task per line. |
| A field left out that the app's form starts with a value for | Filled in with that value (creating only). The API does not do this. |
| A field the app's form hides for the other values given | Sent, with a note that the app drops it. |
| A mode the site does not have | Refused, with the site's modes. |
| A change to tasks of a mode the schema no longer lists (the app keeps such tasks) | There is no field list to look it up in, so it is checked against what there is. A field that listed modes of the site also have is treated as they define it. Any other must be a setting the tasks already hold, and the value of the kind they hold. Anything else is refused; `notes` says what was checked against what. |
| A profile, an account or a proxy group that is not on the instance | Refused. The API stores any id, and the task would start without what was meant. |
| A proxy group given by its name | Sent as its id. |

Nothing is sent when anything is refused, and one answer names every problem. What was changed or
filled in comes back as `notes`. `site_schema(site, mode)` says how to write each field (`sendAs`).

The forms were read from tasks made in the app itself. One was checked the other way round:
Shopify's "Use Rakuten?" was set through the connector and then looked at in the app
([What was tested](https://github.com/hobbes-x/stellar-aio-mcp/wiki/What-was-tested)). With that, every kind of
field in the schemas seen has a verified form. Should a later schema bring a kind the connector
does not know, `sendAs` says "not verified" for it, its value is sent as given, and a note says
so. `strict=false` sends unknown names, choices, modes and forms as given, for an app that is
newer than its schema. Nothing is refused then, so `notes` names what went out that the schema
does not describe: a name it does not have, a choice it does not list, a text its pattern
refuses.

One field has a pattern: Shopify's Price Check (`priceCheck`), in two modes. The API sends that
pattern as an empty object (`{}`), which is what a regular expression of JavaScript becomes in
JSON, so there is nothing to check a text against. Only the message of the app's form
(`patternError`, "Must be a price range like 100-500") says what is wanted. Such a text is sent
as given, with a note that passes the message on, and `site_schema` puts the message in
`sendAs`. A pattern that does arrive as text, bare or written `/.../flags`, is checked: a text
it does not match is refused with the schema's message, and one that Python cannot compile is
passed over like the empty one. That part was not run against a real instance, because no
schema seen gives a pattern as text.

The forms of times and dates were read on a US-English computer, from one task each. No task
made in the app held an hour of one digit, so the app was asked by starting tasks: with a start
time written with two digits (`09:05:00 AM`) a task waited and began at that moment, and with
such an end time it stopped; with one digit (`9:05:00 AM`) it started at once and did not stop,
exactly as with a text that is no time at all. A start or end time therefore always goes out
with two digits. A date (a reservation's Start Date) goes out with its month and day in two
digits, which is how a task made in the app holds them (`01/05/2027 12:00:00 AM`). The form's
date picker stores midnight only, so no date with an hour of one digit was seen; the hour is
padded like the rest.

The schema says in three ways when the app's form hides a field, and each was measured with
stopped tasks: `{field: value}`; `{field: [values]}`, met by any of them, where `""` stands for a
field left empty; and, for `showWhen`, a bare field name, met when that field has a value (so an
OTP choice is dropped from a task that has no account). A `hideWhen` given as a bare field name
dropped nothing, so no note is made for it.

Required fields are left to the app: it refuses a task that lacks one and names it. It also
refuses a mode that needs a profile or a checkout proxy group and gets none, and a few modes want
a profile although their schema does not say so.

The schema is not the whole app. Seen on a real instance:

- The list of sites left out two (`Shape` and `ShapeV2`) whose schema is served all the same when
  asked for by name. `site_schema()` names such a site under `unlisted` when a task group of the
  instance uses it. The app refused to make a task group for either through the API (`Unknown
  site`), so their groups are made in the app.
- An instance can hold tasks of a mode its schema no longer lists (one was seen). The
  app refuses a new task of such a mode (`Unknown mode`). `edit_tasks` still changes such a task,
  and checks the change against the site's listed modes and against what the tasks hold (see the
  table above); `strict=false` sends it as given. Started, such a task does not run: the start
  is taken without an error, and the task says "Invalid Mode" within a second (seen on one task).

Products of a tag group are put in the form the API takes too (`sku` as text, `maxPrice` and `qty`
as numbers), and a key it does not know is refused. The app keeps only the product fields the site
of the group uses: a group for Target keeps the title and the price limit, not the quantity, and
so did a group made for every site. Kept is not the same as used. No mode of Target has a price
limit among its own settings (22 other sites have a `maxPrice` setting, Amazon and Walmart among
them), and whether a task that follows a tag group honours a product's `maxPrice` was not tested,
for Target or for any other site.
