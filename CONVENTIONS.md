# API design conventions

Rules for new operations in `openapi.json`. Older operations don't all follow them yet; bring one in line when you're already changing it, but don't make a breaking change just to align it.

## Reads

### 1. A detail GET returns the resource plus the caller's view of it

A screen that shows one resource loads it with one call. The detail GET embeds everything the screen needs about that resource, as long as it has a **bounded size**: a roster capped by club size, the caller's single note, the caller's role.

Example: `GET /discussion?id=` returns the discussion, its book, `club_id`, `my_role`, the attendance roster and `my_note`.

This keeps one round trip, one consistent snapshot and one loading state per screen. Each Edge Function call verifies the token and looks up the caller's member and club membership again, and each client (mobile, web) would otherwise have to coordinate several calls on its own.

### 2. Unbounded lists get their own paginated endpoint

Anything that can grow without limit (a feed, a history) stays out of the detail GET. It gets its own list operation, paged by cursor:

- Query: `limit` (with a documented default and maximum) and `cursor` (opaque string, omitted for the first page).
- Response: the items plus `next_cursor` (nullable; `null` means the last page).

Use cursors rather than `limit`/`offset` for newest-first lists, where new items arriving between pages would make offsets repeat or skip entries. Refreshing means fetching again without a cursor.

Example: the Discussion screen calls `GET /discussion?id=` and `GET /board-post?discussion_id=` in parallel; neither waits on the other.

### 3. Embedded pieces reuse existing schemas

When a detail GET embeds something that has its own endpoint, it uses the same schema by `$ref` (e.g. `attendance` is a `DiscussionAttendanceRosterResponse`, `my_note` is a `DiscussionNote`). Don't define a second shape for the same data.

## Writes

### 4. Writes go to small endpoints and return what they changed

Writes stay on the sub-resource endpoints (`POST /discussion-attendance`, `PUT /discussion-note`, …), not on the detail endpoint. Each returns the updated piece, so the client patches the screen in place instead of reloading the detail.

### 5. Per-caller state is set and cleared, not toggled

For state that belongs to the caller and is either on or off for a resource (an RSVP, being ready for a discussion), use:

- `POST` to set it: idempotent, returns the existing state if it's already set.
- `DELETE ?<resource>_id=` to clear it: `204`, and a no-op if nothing is set.

The client never needs the id of the underlying row, and a retried request can't flip the state back or fail with a conflict. Only the caller can set or clear their own state.

## Naming

### 6. Caller-specific fields start with `my_`

Fields whose value depends on who is asking: `my_status`, `my_role`, `my_note`, `my_ready`.
