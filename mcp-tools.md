# MCP tool reference

Generated from a live `tools/list` call against `https://api.plannie.io/mcp`. 31 tools.

### `list_events`

List family calendar events in a date range (ISO 8601). Recurring events are expanded into instances. Use get_members first to map member names to ids. Pass query to only get events whose title, location or notes contain that text.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | `string` | **yes** | Range start, ISO 8601 datetime |
| `to` | `string` | **yes** | Range end, ISO 8601 datetime |
| `memberId` | `string` | no | Only events assigned to this member id |
| `query` | `string` | no | Free-text search over title, location and notes (case-insensitive) |

### `create_event`

Create a family calendar event. Times are ISO 8601 with offset. memberIds come from get_members — call it first to resolve names like "Vera" to ids.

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
| `memberIds` | `array` | no | Member ids from get_members |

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
| `memberIds` | `array` | no |  |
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

List the family's to-dos across all lists (or one list), with assignees, deadlines, description and subtasks. Optionally filter by member, deadline or completion.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `listId` | `string` | no | Only tasks on this list (from get_lists) |
| `memberId` | `string` | no | Only tasks assigned to this member (from get_members) |
| `dueBefore` | `string` | no | Only tasks with a deadline at or before this moment, ISO 8601 with offset |
| `completed` | `boolean` | no |  |

### `create_task`

Add a one-off to-do for the family (not a recurring habit/chore). It goes on the family's To-do list unless you pass listId (created if the family has none). Optionally assign it (memberId from get_members), give it a deadline, a description (notes shown when the task is opened) and subtasks.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `label` | `string` | **yes** |  |
| `memberId` | `string` | no | Member id from get_members |
| `listId` | `string` | no | List to add it to (from get_lists). Defaults to the To-do list. |
| `dueDate` | `string` | no | Deadline, ISO 8601 with offset in the household timezone, e.g. 2026-11-02T17:30:00+01:00. For a day with no time, use local midnight. |
| `hasTime` | `boolean` | no | Whether dueDate carries a time of day. Defaults to true unless the time is local midnight. |
| `description` | `string` | no | Notes shown when the task is opened. Each line becomes its own text paragraph, above any subtasks. |
| `subtasks` | `array` | no | Checkable steps inside the task, in order. One level only: subtasks cannot have subtasks. |

### `complete_task`

Mark a to-do (or one of its subtasks) as done. taskId comes from list_tasks.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `taskId` | `string` | **yes** |  |
| `listId` | `string` | no | The task’s list, if known (saves a lookup) |

### `get_lists`

Get all family lists (shopping, packing, …) with their items.

| Name | Type | Required | Description |
| --- | --- | --- | --- |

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

### `check_list_item`

Checks off an item on a family list, marking it complete.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `listId` | `string` | **yes** |  |
| `itemId` | `string` | **yes** |  |

### `get_members`

Get the family members (id, name, nicknames, role, color). Call this first to resolve names or nicknames like "Vera" or "Dad" into the member ids other tools need.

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

List family files, optionally narrowed to one folder, Latest uploads, or starred files. Each file carries its details (summary, dates, facts) and its folderPath. Files has **Latest uploads** (unfiled files: they land there, expire after a set number of days unless moved into a folder, and have a separate cap) and **folders** (kept files count toward the family's storage limit). Storage, Latest-uploads and per-file size caps apply; list_folders reports current usage. Private files and folders are never visible to assistants.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `folderId` | `string` | no | Only files directly in this folder (from list_folders) |
| `inbox` | `boolean` | no | true = only Latest uploads (unfiled); false = only files already kept in a folder |
| `starred` | `boolean` | no | true = only starred files; false = only unstarred files |
| `cursor` | `string` | no | nextCursor from a previous page |
| `limit` | `integer` | no |  |

### `search_files`

Search family files by name and, where the plan supports it, by summary, facts and document text. Each result carries its details and folderPath. Private files never match.

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | `string` | **yes** |  |
| `limit` | `integer` | no |  |

### `get_file_url`

Get a signed URL to view or download a file's bytes. Valid for 10 minutes. Returns an error if the file is still processing.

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
| `memberIds` | `array` | no | Family member ids the document concerns (from get_members) |
| `facts` | `array` | no | Up to 12 facts a parent would look up later, e.g. { "label": "Vaccine", "value": "TBE" }. Replaces the current list. |

### `get_file`

Get one file with its details (summary, dates, people, facts); with includeText, also its document text (up to 20,000 characters).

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
