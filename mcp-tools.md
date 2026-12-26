# MCP tool reference

Generated from a live `tools/list` call against `https://api.plannie.io/mcp`. 41 tools.

### `list_events`

List family calendar events in a date range (ISO 8601). Recurring events are expanded into instances. Use get_members first to map member names to ids. Pass query to only get events whose title, location or notes contain that text.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | `string` | **yes** | Range start, ISO 8601 datetime |
| `to` | `string` | **yes** | Range end, ISO 8601 datetime |
| `memberId` | `string` | no | Only events assigned to this member id. Use `me` for the person who is signed in. |
| `query` | `string` | no | Free-text search over title, location and notes (case-insensitive) |

### `create_event`

Create a family calendar event. Times are ISO 8601 with offset. memberIds come from get_members — call it first to resolve names like "Vera" to ids, or use `me` for the person who is signed in.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | `string` | **yes** |  |
| `startsAt` | `string` | **yes** | ISO 8601 datetime with offset |
| `endsAt` | `string` | **yes** | ISO 8601 datetime with offset |
| `allDay` | `boolean` | no |  |
| `location` | `string` | no |  |
| `notes` | `string` | no |  |
| `meetingUrl` | `string` | no | Video meeting join link (https) |
| `showAs` | `string` | no | Whether the event blocks time; default busy |
| `recurrenceRule` | `string` | no | RRULE string, e.g. FREQ=WEEKLY;BYDAY=TH |
| `memberIds` | `array` | no | Member ids from get_members. Use `me` for the person who is signed in. |

### `update_event`

Update an event. For recurring events set editScope: "this" (one instance, requires instanceStartsAt), "this_and_future", or "all".

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `eventId` | `string` | **yes** |  |
| `title` | `string` | no |  |
| `startsAt` | `string` | no |  |
| `endsAt` | `string` | no |  |
| `allDay` | `boolean` | no |  |
| `location` | `string` | no |  |
| `notes` | `string` | no |  |
| `meetingUrl` | `string | null` | no | Video meeting join link (https); null removes it |
| `showAs` | `string` | no | Whether the event blocks time |
| `memberIds` | `array` | no | Everyone the event is for after the change (member ids from get_members). Use `me` for the person who is signed in. |
| `editScope` | `string` | no |  |
| `instanceStartsAt` | `string` | no | Required when editScope is "this" |

### `delete_event`

Delete an event. For recurring events set scope: "this" (requires instanceStartsAt), "this_and_future", or "all" (default).

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `eventId` | `string` | **yes** |  |
| `scope` | `string` | no |  |
| `instanceStartsAt` | `string` | no |  |

### `list_tasks`

List the family's to-dos across all lists (or one list), with assignees, deadlines, description and subtasks. Optionally filter by member, deadline or completion. To edit, rename or untick a task use update_list_item, to delete it use delete_list_items, to move it use reorder_list_items: pass its listId and its id as the item id.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `listId` | `string` | no | Only tasks on this list (from get_lists) |
| `memberId` | `string` | no | Only tasks assigned to this member (from get_members). Use `me` for the person who is signed in. |
| `dueBefore` | `string` | no | Only tasks with a deadline at or before this moment, ISO 8601 with offset |
| `completed` | `boolean` | no |  |

### `create_task`

Add a one-off to-do for the family (not a recurring habit/chore). It goes on the family's To-do list unless you pass listId (created if the family has none). Optionally assign it (memberId from get_members, or `me` for the person who is signed in), give it a deadline, a description (notes shown when the task is opened), subtasks, and a reward in stars that the assignee earns when it's checked off.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `label` | `string` | **yes** |  |
| `memberId` | `string` | no | Member id from get_members. Use `me` for the person who is signed in. |
| `listId` | `string` | no | List to add it to (from get_lists). Defaults to the To-do list. |
| `dueDate` | `string` | no | Deadline, ISO 8601 with offset in the household timezone, e.g. 2026-11-02T17:30:00+01:00. For a day with no time, use local midnight. |
| `hasTime` | `boolean` | no | Whether dueDate carries a time of day. Defaults to true unless the time is local midnight. |
| `description` | `string` | no | Notes shown when the task is opened. Each line becomes its own text paragraph, above any subtasks. |
| `subtasks` | `array` | no | Checkable steps inside the task, in order. One level only: subtasks cannot have subtasks. |
| `stars` | `integer` | no | Stars (or tickets — the household's reward currency) each assignee earns when the task is checked off. 0–100; only meaningful with an assignee. |

### `complete_task`

Mark a to-do (or one of its subtasks) as done. taskId comes from list_tasks. To untick, edit or rename it use update_list_item; to delete it use delete_list_items.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `taskId` | `string` | **yes** |  |
| `listId` | `string` | no | The task’s list, if known (saves a lookup) |

### `get_lists`

Get the family's shared lists (shopping, packing, …) with their items, plus the connected person's own private lists (visibility: 'personal'). Other members' private lists are never included. Like the app, lists with "Hide done" on (hideDone: true) leave their checked-off items out and say how many in hiddenDoneCount; pass includeDone: true to get those too. A task's paragraph children are its notes, its task children are subtasks.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `includeDone` | `boolean` | no | Also return checked-off items on lists that hide them in the app. Use it to find done items to untick or delete. |

### `add_list_item`

Adds an item to a shopping or to-do list in the family's Plannie. Get listId from get_lists. The item is added at the end of the list. Optionally give it a deadline: with a time of day, the people it's assigned to get a reminder at that moment. Optionally give it a description (notes shown when the task is opened) and subtasks (checkable steps inside the task).

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `listId` | `string` | **yes** |  |
| `label` | `string` | **yes** |  |
| `description` | `string` | no | Notes shown when the task is opened. Each line becomes its own text paragraph, above any subtasks. |
| `subtasks` | `array` | no | Checkable steps inside the task, in order. One level only: subtasks cannot have subtasks. |
| `dueDate` | `string` | no | Deadline, ISO 8601 with offset in the household timezone, e.g. 2026-11-02T17:30:00+01:00. For a day with no time, use local midnight. |
| `hasTime` | `boolean` | no | Whether dueDate carries a time of day. Defaults to true unless the time is local midnight. |
| `stars` | `integer` | no | Stars (or tickets — the household's reward currency) each assignee earns when the task is checked off. 0–100; only meaningful with an assignee. |

### `check_list_item`

Checks off an item on a family list, marking it complete. It stays on the list as done; to untick it use update_list_item with done: false, to remove it use delete_list_items.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `listId` | `string` | **yes** |  |
| `itemId` | `string` | **yes** |  |

### `update_list_item`

Edits or renames a to-do, task or item (or a subtask) on any list the person can see, including their own private lists: its text, notes, deadline, assignees, stars, or whether it is checked off (done: false unticks it). Only the fields you pass change. Get listId and itemId from get_lists or list_tasks (a task is an item on a list: its id is the itemId).

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `listId` | `string` | **yes** |  |
| `itemId` | `string` | **yes** | The item or subtask id from get_lists |
| `label` | `string` | no | New text for the item |
| `description` | `string` | no | The item's notes, shown when it is opened. Replaces the current notes; each line becomes a paragraph. Pass an empty string to remove them. Not available on subtasks. |
| `dueDate` | ` | null` | no | Deadline, ISO 8601 with offset in the household timezone, e.g. 2026-11-02T17:30:00+01:00. For a day with no time, use local midnight. Pass null to remove the deadline. |
| `hasTime` | `boolean` | no | Whether dueDate carries a time of day. Defaults to true unless the time is local midnight. |
| `done` | `boolean` | no | true checks the item off, false unticks it |
| `memberIds` | `array` | no | Who the item is assigned to (ids from get_members). Replaces the current assignees; [] unassigns. Use `me` for the person who is signed in. |
| `stars` | `integer` | no | Stars (or tickets — the household's reward currency) each assignee earns when the task is checked off. 0–100; only meaningful with an assignee. 0 removes the reward. |

### `delete_list_items`

Permanently deletes to-dos, tasks or items (or subtasks) from any list the person can see, including their own private lists, together with their notes and subtasks. Unlike check_list_item, nothing is kept. To clear out checked-off items, call get_lists with includeDone: true and pass the done items' ids. Ids from list_tasks work too. There is no undo: delete only what the person asked for.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `listId` | `string` | **yes** |  |
| `itemIds` | `array` | **yes** | Item or subtask ids from get_lists |

### `reorder_list_items`

Puts the to-dos, tasks or items on a list (shared, or the person's own private one) in a new order (or a task's subtasks, with parentId). Pass the items to move in the order they should appear. Anything you leave out, such as headings or hidden checked-off items, keeps its place, and the items you pass fill the remaining places in your order. To move an item above a heading, include the heading's id too.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `listId` | `string` | **yes** |  |
| `itemIds` | `array` | **yes** | Ids from get_lists, in the new order |
| `parentId` | `string` | no | Reorder this task's subtasks instead of the list's top-level items |

### `get_members`

Get the family members (id, name, nicknames, role, color). Call this first to resolve names or nicknames like "Vera" or "Dad" into the member ids other tools need. Each member has `isMe`: `true` marks the person who is signed in (the adult who connected you). Use `me` for the person who is signed in wherever a tool takes a member; a family-wide API key has no `me`.

| Name | Type | Required | Description |
| --- | --- | --- | --- |

### `get_activity`

Recent household activity (what agents and family members did), newest first.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | `integer` | no |  |
| `cursor` | `string` | no | nextCursor from the previous page |

### `get_meal_plan`

Get the scheduled meals for the 7-day week starting at weekStart, including each meal's recipe (title, emoji, ingredients). Use list_recipes to see the full recipe library, or set_meal to schedule one.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `weekStart` | `string` | **yes** | YYYY-MM-DD — the first of the 7 days returned |

### `list_recipes`

List the household recipe library (id, name, emoji, servings, prep time, ingredients and instructions as plain text, structured ingredients with amount/unit/name, steps, cuisine and meal-type tags, the household star rating, and where an imported recipe came from: sourceUrl, sourcePlatform (web, tiktok, instagram, youtube, facebook or pinterest) and, for a social post, the creator as sourceAuthorName/sourceAuthorUrl). Use this to find a recipeId for set_meal, or to check whether a recipe already exists before creating a new one.

| Name | Type | Required | Description |
| --- | --- | --- | --- |

### `create_recipe`

Save a full recipe to the household library: name, ingredients, steps, servings and time. Write it in the language the person is using; do not translate. If a recipe with that name may already exist, check list_recipes first and use update_recipe on it. To put the new recipe on the meal plan, pass the returned id to set_meal. A recipe looks much better with a photo: when the recipe comes from a web page, pass that page's main photo of the dish as imageUrl. When the result has a "next" field, follow it to give the recipe a photo.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | `string` | **yes** |  |
| `ingredients` | `array` | no | The whole ingredient list, one per line with amount and unit, e.g. "800 g chuck steak" or "2 dl red wine". Amounts are parsed for scaling and shopping lists. |
| `instructions` | `string` | no | All the steps, numbered ("1. Brown the meat.", "2. Add the wine."), each step on its own line. |
| `servings` | `integer` | no | How many people the amounts are for |
| `prepMinutes` | `integer` | no | Total time in minutes |
| `emoji` | `string` | no | One emoji for the dish |
| `imageUrl` | `string` | no | The main photo of the dish on the web page the recipe came from (an http(s) image URL). Plannie stores its own copy. |

### `update_recipe`

Change an existing recipe, or fill in one that only has a name. Fields you leave out are unchanged. ingredients and instructions each replace what is stored, so send the complete list or the complete steps, not just the changed line (read the current ones with list_recipes). To change the photo, use set_recipe_photo.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `recipeId` | `string` | **yes** | Recipe id from list_recipes or get_meal_plan |
| `name` | `string` | no |  |
| `ingredients` | `array` | no | The whole ingredient list, one per line with amount and unit, e.g. "800 g chuck steak" or "2 dl red wine". Amounts are parsed for scaling and shopping lists. |
| `instructions` | `string` | no | All the steps, numbered ("1. Brown the meat.", "2. Add the wine."), each step on its own line. |
| `servings` | `integer` | no | How many people the amounts are for |
| `prepMinutes` | `integer` | no | Total time in minutes |
| `emoji` | `string` | no | One emoji for the dish |

### `find_recipe_photos`

Search stock photos (Pexels) of a dish, to give a recipe a photo when you have none from its source. Returns the search query and photos (id, alt text, thumbUrl, photographer credit); pick the one that best matches the dish and pass its id and the query to set_recipe_photo. For more, call again with page 2 and the returned query.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | `string` | **yes** | The dish name, in any language, e.g. the recipe name |
| `ingredients` | `array` | no | Main ingredients, to narrow the search |
| `query` | `string` | no | Your own search words (English works best); also the query to page on |
| `page` | `integer` | no |  |

### `set_recipe_photo`

Give a recipe a photo, replacing the one it has. Pass exactly one source: photoId + query from find_recipe_photos (a Pexels photo, credited in Plannie), imageUrl (a photo on the web, such as the main photo on the page the recipe came from), or dataBase64 (the person's own photo, JPEG/PNG/WebP/HEIC up to 8 MB).

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `recipeId` | `string` | **yes** | Recipe id from create_recipe or list_recipes |
| `photoId` | `string` | no | A photo id from find_recipe_photos |
| `query` | `string` | no | The query find_recipe_photos returned (required with photoId) |
| `imageUrl` | `string` | no | An http(s) image URL |
| `dataBase64` | `string` | no | Base64 image bytes (a data: prefix is fine) |

### `set_meal`

Schedule a recipe into a meal-plan cell (date + mealType). Provide an existing recipeId (from list_recipes/get_meal_plan) or a recipeName — if no recipe with that name exists yet (case-insensitive match), a recipe with only that name is created, which suits a quick note like "leftovers". When you have ingredients or steps, call create_recipe first and pass its id here (or update_recipe if the recipe exists). A mealtime holds up to 10 dishes in order (slot 0 first), e.g. starter, main course and dessert. By default this sets the first dish (replacing it); pass addDish: true to add another dish after the ones already there, or slot to set the dish at that position.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `date` | `string` | **yes** | YYYY-MM-DD |
| `mealType` | `string` | **yes** |  |
| `recipeId` | `string` | no | Existing recipe id. Omit to resolve by recipeName instead. |
| `recipeName` | `string` | no | Recipe name to find (case-insensitive) or auto-create if not found. Ignored when recipeId is given. |
| `slot` | `integer` | no | Dish position in the mealtime (0 = first, the default). The dish there is replaced; a position past the last dish adds one. |
| `addDish` | `boolean` | no | Add this as another dish after the ones already planned for the mealtime, instead of replacing one. |

### `remove_meal`

Unschedule a meal by id (from get_meal_plan).

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `mealId` | `string` | **yes** | ScheduledMeal id from get_meal_plan |

### `list_folders`

List every family folder (top-level and nested), plus the storage/inbox usage meters and the current Latest-uploads count. Files has **Latest uploads** (unfiled files: they land there, expire after a set number of days unless moved into a folder, and have a separate cap) and **folders** (kept files count toward the family's storage limit). Storage, Latest-uploads and per-file size caps apply; list_folders reports current usage. Private files and folders are never visible to assistants.

| Name | Type | Required | Description |
| --- | --- | --- | --- |

### `list_files`

List family files, optionally narrowed to one folder, Latest uploads, or starred files. Each file carries its details (summary, dates, facts), its folderPath and its kind ("upload" for a stored file, "document" for a Plannie document: read it with get_document). Files has **Latest uploads** (unfiled files: they land there, expire after a set number of days unless moved into a folder, and have a separate cap) and **folders** (kept files count toward the family's storage limit). Storage, Latest-uploads and per-file size caps apply; list_folders reports current usage. Private files and folders are never visible to assistants.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `folderId` | `string` | no | Only files directly in this folder (from list_folders) |
| `inbox` | `boolean` | no | true = only Latest uploads (unfiled); false = only files already kept in a folder |
| `starred` | `boolean` | no | true = only starred files; false = only unstarred files |
| `cursor` | `string` | no | nextCursor from a previous page |
| `limit` | `integer` | no |  |

### `search_files`

Search family files by name and, where the plan supports it, by summary, facts and document text. Each result carries its details, folderPath and kind ("upload" or "document"; read a document with get_document). Private files never match.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | `string` | **yes** |  |
| `limit` | `integer` | no |  |

### `get_file_url`

Get a signed URL to view or download a file's bytes. Valid for 10 minutes. Returns an error if the file is still processing. A Plannie document (kind "document") has no download: read it with get_document.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `fileId` | `string` | **yes** | File id from list_files/search_files |
| `disposition` | `string` | no | inline (default) to view, attachment to force a download |

### `upload_file`

Upload a file to the family's Latest uploads (or straight into a folder with folderId). Files has **Latest uploads** (unfiled files: they land there, expire after a set number of days unless moved into a folder, and have a separate cap) and **folders** (kept files count toward the family's storage limit). Storage, Latest-uploads and per-file size caps apply; list_folders reports current usage. Private files and folders are never visible to assistants. For a file of 10 MB or less, pass dataBase64 and it uploads immediately. For a larger file, pass sizeBytes instead (omit dataBase64): the result is a presigned upload target and instructions for completing the upload yourself. To file it straight away, pass folderPath (e.g. "Alva/Vaccination") instead of folderId, and details to record its dates, people and facts. Filing convention: a document about one person goes under that person first ("Alva/Vaccination"); anything else topic first ("Sports/Football/Rules"). At most 3 levels; existing folders are reused by name, missing ones are created.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | `string` | **yes** | Filename including its extension |
| `contentType` | `string` | **yes** | MIME type — must match the filename's extension |
| `dataBase64` | `string` | no | Base64-encoded file bytes, 10 MB decoded or less |
| `sizeBytes` | `integer` | no | Required instead of dataBase64 for a file over the base64 limit |
| `folderId` | `string` | no | Destination folder; omit to land in Latest uploads |
| `folderPath` | `string` | no | Folder path like "Alva/Vaccination"; missing folders are created. Use instead of folderId, never both. |
| `details` | `object` | no | Dates, people and facts to record on the file |

### `move_file`

Move a file into a folder, by folderId or by folderPath (missing folders are created). For a Latest-uploads file this is also "Keep" — it stops expiring and starts counting toward storage. Filing convention: a document about one person goes under that person first ("Alva/Vaccination"); anything else topic first ("Sports/Football/Rules"). At most 3 levels; existing folders are reused by name, missing ones are created.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `fileId` | `string` | **yes** |  |
| `folderId` | `string` | no | Destination folder id, from list_folders |
| `folderPath` | `string` | no | Destination path like "Alva/Vaccination"; use instead of folderId, never both |

### `update_file_details`

Record a file's details: category, one-line summary, dates (YYYY-MM-DD: documentDate, dueAt, validUntil), the family members it concerns, and up to 12 labelled facts. Fields you send replace the current ones; fields you leave out are kept. Plannie's own document reading never overwrites what you set.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `fileId` | `string` | **yes** |  |
| `category` | `string` | no | Document type |
| `summary` | `string | null` | no | One line, at most 140 characters |
| `documentDate` | `string | null` | no | YYYY-MM-DD: when the document was issued, taken or given |
| `dueAt` | ` | null` | no | YYYY-MM-DD: the next deadline, renewal or dose |
| `validUntil` | ` | null` | no | YYYY-MM-DD: expiry date |
| `memberIds` | `array` | no | Family member ids the document concerns (from get_members). Use `me` for the person who is signed in. |
| `facts` | `array` | no | Up to 12 facts a parent would look up later, e.g. { "label": "Vaccine", "value": "TBE" }. Replaces the current list. |

### `get_file`

Get one file with its details (summary, dates, people, facts) and its kind ("upload" or "document"); with includeText, also its extracted text (up to 20,000 characters). For a Plannie document use get_document.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `fileId` | `string` | **yes** | File id from list_files/search_files |
| `includeText` | `boolean` | no | true to include the document text |

### `rename_file`

Rename a file.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `fileId` | `string` | **yes** |  |
| `name` | `string` | **yes** |  |

### `delete_file`

Delete a family file. It goes to Recently deleted, where a family member can restore it from the app for 30 days.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `fileId` | `string` | **yes** |  |

### `create_folder`

Create a family folder (always visible to the whole household — agents cannot create private folders).

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | `string` | **yes** |  |
| `color` | `string` | no | Defaults to "sky" |
| `parentId` | `string` | no | Parent folder id; omit to create at the top level |

### `create_document`

Create a Plannie document (a page of text the family can read and edit in Files), optionally with starting text as Markdown and in a folder. `name` is the title; a leading "# Title" line in the Markdown is dropped. Markdown subset: `##`-`####` headings (levels 1-3), `-` bullets, `1.` numbers, `- [ ]` / `- [x]` checklists, `---` dividers, pipe tables (up to 6 columns and 40 rows), **bold**, _italic_ and [links](https://...). Anything else becomes a paragraph. A document has at most 200 blocks and 2,000 characters per block; over that the answer is 422 with the reason and nothing is changed. Images cannot be added. Returns the file; use get_document to read it back.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | `string` | **yes** | Document name, used as its title |
| `markdown` | `string` | no | Starting text as Markdown |
| `folderId` | `string` | no | Folder id from list_folders; omit for the top level |

### `get_document`

Read a Plannie document as Markdown (title as "# …", headings, lists, "- [ ]" checklists, tables). Use the fileId of a file whose kind is "document" (list_files, search_files).

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `fileId` | `string` | **yes** | A document's file id |

### `update_document`

Replace the WHOLE text of a document with new Markdown. The previous text is kept as a version the owner can restore. A leading "# Title" line renames the document; without one the title stays. To add to the end instead, use append_to_document. Needs edit rights: this acts with the rights of the adult who connected you. Markdown subset: `##`-`####` headings (levels 1-3), `-` bullets, `1.` numbers, `- [ ]` / `- [x]` checklists, `---` dividers, pipe tables (up to 6 columns and 40 rows), **bold**, _italic_ and [links](https://...). Anything else becomes a paragraph. A document has at most 200 blocks and 2,000 characters per block; over that the answer is 422 with the reason and nothing is changed. Images cannot be added. An image line stays an image only if that image is already in the document; read it with get_document first and keep those lines.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `fileId` | `string` | **yes** | A document's file id |
| `markdown` | `string` | **yes** | The complete new text as Markdown |

### `append_to_document`

Add Markdown to the end of a document; nothing already in it changes. A "#" line becomes a level 1 heading. Needs edit rights: this acts with the rights of the adult who connected you. Markdown subset: `##`-`####` headings (levels 1-3), `-` bullets, `1.` numbers, `- [ ]` / `- [x]` checklists, `---` dividers, pipe tables (up to 6 columns and 40 rows), **bold**, _italic_ and [links](https://...). Anything else becomes a paragraph. A document has at most 200 blocks and 2,000 characters per block; over that the answer is 422 with the reason and nothing is changed. Images cannot be added.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `fileId` | `string` | **yes** | A document's file id |
| `markdown` | `string` | **yes** | Markdown to add |

### `list_notes`

List the family notes (short post-its) that are up now and that the adult who connected you may see: notes to the whole family, notes sent to them and notes they wrote. For notes they wrote, `recipients` shows each person's seenAt and ackedAt, so you can tell who has read or confirmed. Use get_members to turn member ids into names. Reading notes here does not mark them as read.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `waitingForMe` | `boolean` | no | Only notes waiting for the adult who connected you to read or confirm |

### `create_note`

Put up a note (a short post-it, up to 500 characters) as the adult who connected you. It goes to the whole family (default) or to chosen members, and everyone it is sent to gets a push. A note to the whole family also shows on shared screens, where anyone passing can read it; a note to chosen members never does. You can ask each person to confirm they have read it, and set when it comes down (end of today or a date and time); otherwise it comes down by itself when everyone it was sent to has read it (and after 14 days at the latest), while a note to only yourself stays until taken down. Use list_notes later to see who has confirmed.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `text` | `string` | **yes** | The note, up to 500 characters |
| `audience` | `string` | no | `family` = everyone (default), `members` = only the people in memberIds |
| `memberIds` | `array` | no | For audience `members`: member ids from get_members. An empty list means only the adult who connected you (a reminder to themselves). Use `me` for the person who is signed in. |
| `askToConfirm` | `boolean` | no | Ask each person to confirm they have read it |
| `color` | `string` | no | Post-it colour from the family palette. Omit for the adult's own colour |
| `until` | `string` | no | When it comes down: "endOfToday" or an ISO 8601 date and time with offset, e.g. 2026-12-11T18:00:00+01:00. Omit to have it come down when everyone has read it |

### `remove_note`

Take down a note the adult who connected you wrote. It disappears for everyone at once. Notes written by someone else cannot be taken down here.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `noteId` | `string` | **yes** | A note id from list_notes |
