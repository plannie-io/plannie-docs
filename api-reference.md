# API reference (overview)

Base URL: `https://api.plannie.io/v1`. Every endpoint takes a Bearer token: a
`fam_live_…` API key or an OAuth access token. Full request/response
schemas: [openapi.json](./openapi.json) (fetched live from `https://api.plannie.io/openapi.json` — always in sync with the
deployed API), or browse them at `https://api.plannie.io/docs`.

## members

Read-only household member directory — use it to resolve the member ids referenced by events, tasks, chores and check-ins. `isMe: true` marks the caller's own member (the signed-in person, or the adult who connected an assistant); `me` is accepted wherever a member id is. Available to any valid key, no scope required.

| Endpoint | Summary |
| --- | --- |
| `GET /v1/households/me/members` | List household members |

## events

Calendar events on the family calendar, including recurring events. Busy-only calendars come back masked (`privacy: "busy"`) for API keys, except a connected assistant acting for that calendar's owner. Scopes: `calendar.read` / `calendar.write`.

| Endpoint | Summary |
| --- | --- |
| `GET /v1/events/` | List calendar events |
| `POST /v1/events/` | Create a calendar event |
| `GET /v1/events/{id}` | Get an event |
| `PATCH /v1/events/{id}` | Update an event |
| `DELETE /v1/events/{id}` | Delete an event |
| `POST /v1/events/{id}/start-shift` | Push an event start (event countdown) |

## tasks

The older family task board, which the Plannie app no longer shows. For to-dos people will see, add `task` blocks to a list (see `lists`). Scopes: `tasks.read` / `tasks.write`.

| Endpoint | Summary |
| --- | --- |
| `GET /v1/tasks/` | List tasks |
| `POST /v1/tasks/` | Create a task |
| `PATCH /v1/tasks/{id}` | Update or complete a task |
| `DELETE /v1/tasks/{id}` | Delete a task |

## chores

Recurring chores with per-member assignments and star values. Read-only through the API (`chores.read`); chores are managed and completed in the app.

| Endpoint | Summary |
| --- | --- |
| `GET /v1/chores/` | List chores |

## check-ins

Recurring check-in prompts family members answer (mood, gratitude, …). Scopes: `checkins.read` / `checkins.write`.

| Endpoint | Summary |
| --- | --- |
| `GET /v1/check-ins/` | List check-ins |
| `POST /v1/check-ins/` | Create a check-in |
| `PATCH /v1/check-ins/{id}` | Update a check-in |
| `DELETE /v1/check-ins/{id}` | Delete a check-in |

## lists

Lists (grocery, packing, notes) with sections and blocks — checklist items, headings, text, dividers and photos. Text blocks carry a `contentFormat` (`plain` or `md`); photo blocks carry a read-only `meta`. Scopes: `lists.read` / `lists.write`.

| Endpoint | Summary |
| --- | --- |
| `POST /v1/lists/sections/` | Create a list section |
| `PATCH /v1/lists/sections/reorder` | Reorder sections |
| `PATCH /v1/lists/sections/{id}` | Rename a section |
| `DELETE /v1/lists/sections/{id}` | Delete a section |
| `GET /v1/lists/pexels/search` | Search cover photos |
| `GET /v1/lists/` | Get all lists |
| `POST /v1/lists/` | Create a list |
| `PATCH /v1/lists/reorder` | Reorder lists in a section |
| `PATCH /v1/lists/{id}` | Rename a list |
| `DELETE /v1/lists/{id}` | Delete a list |
| `PATCH /v1/lists/{id}/settings` | Update list settings |
| `PATCH /v1/lists/{id}/move` | Move a list to another section |
| `POST /v1/lists/{id}/cover` | Upload a list cover image |
| `DELETE /v1/lists/{id}/cover` | Remove a list cover |
| `POST /v1/lists/{id}/cover/pexels` | Set a list cover from Pexels |
| `PATCH /v1/lists/{id}/cover/visibility` | Hide or show a list cover |
| `POST /v1/lists/{listId}/blocks/` | Add a block to a list |
| `DELETE /v1/lists/{listId}/blocks/` | Delete several blocks |
| `POST /v1/lists/{listId}/blocks/bulk` | Add several blocks at once |
| `PATCH /v1/lists/{listId}/blocks/{blockId}` | Update a block |
| `DELETE /v1/lists/{listId}/blocks/{blockId}` | Delete a block |
| `PATCH /v1/lists/{listId}/blocks/{blockId}/convert` | Convert a block to another type |
| `POST /v1/lists/{listId}/blocks/image` | Add a photo block to a list |
| `PATCH /v1/lists/{listId}/blocks/reorder` | Reorder blocks |
| `PATCH /v1/lists/{listId}/blocks/{blockId}/move` | Move a block to another list |

## notes

Notes: short post-its a family member puts up for the whole family or chosen members, optionally asking each person to confirm they have read them, shown in the app and by push. A note to the whole family also shows on shared screens; a note to chosen people never does. A connected assistant (OAuth) acts as the adult who connected it: it sees what that adult may see, writes as that adult and takes down only that adult's notes. A manual API key sees notes to the whole family only and cannot write. Scope: `notes`.

| Endpoint | Summary |
| --- | --- |
| `GET /v1/notes/` | List notes |
| `POST /v1/notes/` | Put up a note |
| `DELETE /v1/notes/{id}` | Take down a note |

## activity

The household activity feed: an audit trail of changes with actor attribution (app member or API key). Scope: `activity.read`.

| Endpoint | Summary |
| --- | --- |
| `GET /v1/activity/` | List activity |

## recipes

The household recipe box that meal planning draws from. Scopes: `meals.read` / `meals.write`.

| Endpoint | Summary |
| --- | --- |
| `GET /v1/recipes/` | List recipes |
| `POST /v1/recipes/` | Create a recipe |
| `PATCH /v1/recipes/{id}` | Update a recipe |
| `DELETE /v1/recipes/{id}` | Delete a recipe |
| `POST /v1/recipes/{id}/image` | Upload a recipe photo |
| `DELETE /v1/recipes/{id}/image` | Remove a recipe photo |
| `POST /v1/recipes/{id}/image/url` | Set a recipe photo from a URL |
| `POST /v1/recipes/{id}/image/stock` | Set a recipe photo from photo search |
| `POST /v1/recipes/photo-search` | Search dish photos |
| `PUT /v1/recipes/{id}/rating` | Rate a recipe |
| `DELETE /v1/recipes/{id}/rating` | Remove a recipe rating |

## meals

The weekly meal plan: breakfast, lunch, dinner and snack slots per day. Scopes: `meals.read` / `meals.write`.

| Endpoint | Summary |
| --- | --- |
| `POST /v1/meals/grocery` | Generate a grocery list from the meal plan |
| `POST /v1/meals/grocery/items` | Add ingredients to the grocery list |
| `GET /v1/meals/` | Get the meal plan for a week or a date range |
| `POST /v1/meals/` | Schedule a meal |
| `PATCH /v1/meals/{id}` | Move a scheduled meal |
| `DELETE /v1/meals/{id}` | Remove a meal from the plan |

## files

The family document library ("Files"): folders, Latest uploads (unfiled files that expire unless kept into a folder), starred files, search, signed download URLs, uploads and a base64 ingest shortcut for agents. API keys see and act on family files only; private files and folders always return 404. File details (dates, people, labelled facts) via `PUT /files/{id}/details`, and filing by folder path (missing folders created) via `POST /files/{id}/file-to`. Scope: `files`. Requires the Premium + MCP plan.

| Endpoint | Summary |
| --- | --- |
| `GET /v1/library/home` | Files home |
| `GET /v1/library/folders` | Flat list of every visible, non-deleted folder — powers the sidebar tree |
| `POST /v1/library/folders` | Create a folder |
| `GET /v1/library/folders/{id}/items` | List a folder's subfolders and files |
| `GET /v1/library/files` | Search/list files — full-text search (name + summary + extracted text) for Premium, name-only for Free |
| `GET /v1/library/files/{id}` | Get a file |
| `PATCH /v1/library/files/{id}` | Rename, recolor, or star/unstar a file |
| `DELETE /v1/library/files/{id}` | Soft-delete a file |
| `POST /v1/library/files/{id}/move` | Move a file into a folder (also the "Keep" action for an inbox file) |
| `PUT /v1/library/files/{id}/details` | Set a file's details (dates, people, facts) |
| `POST /v1/library/files/{id}/file-to` | File a file by folder path, creating missing folders |
| `POST /v1/library/files/{id}/restore` | Restore a soft-deleted file |
| `POST /v1/library/uploads` | Start a file upload |
| `POST /v1/library/uploads/{id}/complete` | Confirm a file upload |
| `GET /v1/library/files/{id}/url` | Get a signed download URL for a file |
| `POST /v1/library/files/ingest` | Upload a small file from base64 (API keys only) |
| `POST /v1/library/documents` | Create a document |
| `PATCH /v1/library/files/{id}/document-settings` | Change a document's edit settings |
| `POST /v1/library/files/{id}/copy` | Copy a document |
| `GET /v1/library/files/{id}/document` | Read a document's content |
| `PUT /v1/library/files/{id}/document` | Replace a document's text from Markdown |
| `POST /v1/library/files/{id}/doc/check` | Tick or untick a checklist item in a document |
| `GET /v1/library/files/{id}/versions` | List a document's versions |
| `GET /v1/library/files/{id}/versions/{versionId}` | Read one version of a document |
| `POST /v1/library/files/{id}/versions/{versionId}/restore` | Restore an earlier version of a document |
| `POST /v1/library/files/{id}/document/append` | Add Markdown to the end of a document |
| `POST /v1/library/files/{id}/doc/read` | Mark a document as read |
| `POST /v1/library/files/{id}/doc/images` | Upload an image for a document |
