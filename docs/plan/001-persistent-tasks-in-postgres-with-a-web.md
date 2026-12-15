---
plan_id: 001-persistent-tasks-in-postgres-with-a-web
spec: 001-persistent-tasks-in-postgres-with-a-web
feature: Tasks kept in a Postgres database of the system, listed and created on the web UI's start page
gitops_app: ika100-demo/taskboard47-gitops
status: completed
repos:
- id: taskboard47-gitops
  shape: gitops-app
  summary: Postgres database for the Task API, two API instances in dev, API_URL wiring for the web
  acs:
  - AC-001.1
  - AC-001.2
  - AC-001.4
  - AC-001.6
  order: before-merge
  gitops:
  - resource: postgres
  - uses: postgres
    component: taskboard47-api
  - replicas: 2
    component: taskboard47-api
    instance: dev
  - env:
      API_URL: http://taskboard47-api
    component: taskboard47-web
  arguments: |
    `postgres` is a database resource run in-cluster by the platform's CloudNativePG operator (no backup, a non-goal).
    `uses` gives taskboard47-api DATABASE_URL and PG* from the connection Secret. API_URL is the in-cluster Service
    address (port 80), read only by the web's server side.
  depends_on: []
  done: true
- id: taskboard47-api
  shape: service-python
  summary: Keep tasks in the system's Postgres database
  acs:
  - AC-001.1
  - AC-001.2
  - AC-001.3
  - AC-001.6
  - AC-001.8
  criteria:
  - Given tasks were created through POST /tasks, when every instance of the service is replaced (restart
    or redeploy) and started again with the same DATABASE_URL, then GET /tasks answers 200 with every
    one of those tasks, each with the same id, title and due_date as before, in creation order (system
    AC-001.1) (replaces AC-001.7)
  - Given two instances of the service run against the same database, when a task is created through POST
    /tasks on one of them, then every following GET /tasks on either instance contains that task exactly
    once, and ids stay unique across both (system AC-001.2)
  - Given tasks are kept in the database, when a client sends POST /tasks with a valid body, then it answers
    201 with a positive integer id, the trimmed title and due_date as YYYY-MM-DD or null, and a following
    GET /tasks answers 200 with a JSON array that contains the task as its last entry (system AC-001.3,
    AC-001.6)
  - Given tasks are kept in the database, when a client sends POST /tasks with a title missing, not a
    string, empty or whitespace-only after trimming, or longer than 200 characters, or a due_date that
    is not a calendar date YYYY-MM-DD, then it answers 422 with the FastAPI detail list whose loc names
    title or due_date, and no task is stored (system AC-001.3)
  - Given the database holds no task, when a client sends GET /tasks, then it answers 200 with [] (system
    AC-001.3) (replaces AC-001.4)
  - 'Given the database cannot be reached, when a client sends GET /tasks or POST /tasks, then it answers
    503 with {"detail": "database unavailable"} within 3 seconds and stores nothing, GET /ready answers
    503, GET /health answers 200, and the service still starts when the database is down at start (system
    AC-001.8)'
  - Given the database was unreachable, when it becomes reachable again, then without a restart GET /ready
    answers 200 within 10 seconds and the task endpoints answer as before, the table being created on
    first connection if it does not exist (system AC-001.8, AC-001.1)
  arguments: |
    Connection from DATABASE_URL only (set by the gitops entry). Schema creation must be idempotent and safe when two
    instances start at once. Creation order is ascending id. Tasks held in memory at the switch are dropped (A5).
  depends_on: []
  done: true
- id: taskboard47-web
  shape: web-nextjs
  summary: Task list and create form on the start page
  acs:
  - AC-001.4
  - AC-001.5
  - AC-001.6
  - AC-001.7
  - AC-001.8
  criteria:
  - Given GET /tasks of the API answers 200 with tasks, when a user opens /, then the page shows a list
    with one entry per task in the order the API returned them, each showing its title and its due_date
    as YYYY-MM-DD, or No due date when due_date is null, together with the create form (title field, due
    date picker, submit button) (system AC-001.4)
  - Given GET /tasks of the API answers 200 with [], when a user opens /, then the page shows the text
    No tasks yet instead of a list, together with the create form (system AC-001.5)
  - Given / is open, when a user enters a title of 1 to 200 characters after trimming, optionally picks
    a due date, and submits, then the web sends POST /tasks to the API with {title, due_date as YYYY-MM-DD
    or null} and, on 201, within 5 seconds shows the returned task as the last entry of the list without
    a full page reload and clears both fields (system AC-001.6)
  - Given / is open, when a user submits an empty or whitespace-only title or one longer than 200 characters,
    then the page shows Enter a title of 1 to 200 characters. next to the title field, keeps what was
    typed, and sends no request to the API (system AC-001.7)
  - Given / is open, when the API answers a submit with 422 naming title, then the page shows Enter a
    title of 1 to 200 characters. next to the title field and keeps what was typed (system AC-001.7)
  - Given the API cannot be reached, does not answer within 3 seconds, or answers GET /tasks with 503
    or any status the contract does not list, when a user opens /, then the page answers 200 and shows
    Tasks could not be loaded. Please try again later. instead of the list, with the create form still
    shown (system AC-001.8)
  - Given / is open, when the API cannot be reached, does not answer within 3 seconds, or answers POST
    /tasks with 503, a 422 not naming title, or any status the contract does not list, then the page shows
    The task could not be saved. Please try again., keeps what was typed, and leaves the list unchanged
    (system AC-001.8)
  arguments: |
    The browser talks only to the web; the web's server side calls the API at API_URL (server-only env var, never
    NEXT_PUBLIC_). /api/ready does not depend on the API, so the page can show the error messages. Replace the
    template start page.
  depends_on: []
  done: true
gitops_pin:
- service: taskboard47-api
  overlay: dev
  apply_after: taskboard47-api
  note: the database and DATABASE_URL are in place from the gitops entry, so the persistent API can roll
    out as soon as it merges
- service: taskboard47-web
  overlay: dev
  apply_after: taskboard47-web
  note: API_URL is wired by the gitops entry and the task interface is unchanged, so the web does not
    wait for the API
---

## taskboard47-gitops — Postgres database, two API instances in dev, API_URL wiring

**Shape:** `gitops-app` · **Criteria:** AC-001.1, AC-001.2, AC-001.4, AC-001.6 · **Depends on:** []

The system has no database and the web has no address of the API. This entry declares the `postgres` database
resource (in-cluster, CloudNativePG, A1/A11), lets `taskboard47-api` use it (DATABASE_URL, PG*), runs the API with
2 instances in dev so AC-001.2 holds where it is tested, and sets `API_URL` for the web to the API's in-cluster
Service (A2). It lands before the components merge: the API image pinned today ignores DATABASE_URL and the web
image ignores API_URL, so the change is safe on its own. The API has only a dev instance today, so `replicas` is set
for dev; staging gets its instances through `/instance:promote` later.

## taskboard47-api — Keep tasks in the system's Postgres database

**Shape:** `service-python` · **Criteria:** AC-001.1, AC-001.2, AC-001.3, AC-001.6, AC-001.8 · **Depends on:** []

Swaps the in-memory store for Postgres behind the unchanged task interface (A3). It owns durability (AC-001.1, which
supersedes its AC-001.7 "restart empties the list", A4), consistency across instances (AC-001.2), the guard on the
interface (AC-001.3), the API side of AC-001.6 (the created task is in `GET /tasks`) and the 503 / not-ready
behaviour without a database (AC-001.8, A9). It provides the shared input rules.

## taskboard47-web — Task list and create form on the start page

**Shape:** `web-nextjs` · **Criteria:** AC-001.4, AC-001.5, AC-001.6, AC-001.7, AC-001.8 · **Depends on:** []

Replaces the template start page with the list and the form (A6), validates the title with the API's rule before
sending (A7), shows due dates as returned (A8) and the two failure messages (AC-001.8). It consumes the shared rules
and calls the API from its server side only (A2). It needs no ordering against the API: the contract below is the
API's existing interface plus the 503.

One decomposition: the database is a system resource (gitops), storage is the API's concern, the page is the web's;
no shared library, because the two repos share only the HTTP contract.

## Contract

Provider: `taskboard47-api`. Consumer: `taskboard47-web` (server side), at `API_URL` (`http://taskboard47-api` in
every environment). No authentication (A10). JSON bodies, `Content-Type: application/json`.

**Task object:** `{"id": <positive integer>, "title": <string, 1..200 characters, trimmed>, "due_date": <"YYYY-MM-DD" | null>}`

| Call | Request | Responses |
|---|---|---|
| `GET /tasks` | none | `200` JSON array of every task, ascending creation order (ascending `id`), `[]` when none; `503` `{"detail": "database unavailable"}` |
| `POST /tasks` | `{"title": string, "due_date": "YYYY-MM-DD" \| null}` (`due_date` optional, default null) | `201` the created task; `422` validation error (see Errors), nothing stored; `503` `{"detail": "database unavailable"}`, nothing stored |
| `GET /ready` | none | `200` `{"status": "ready"}` when the database answers; `503` when it does not (Kubernetes stops sending traffic) |
| `GET /health` | none | `200` `{"status": "ok"}` whenever the process runs, database or not |

The API stores the title with leading and trailing whitespace removed and returns it so. Dates in the past are
accepted. No pagination, no other endpoints, no events.

### Rules

```yaml
rules:
  - id: title-required
    endpoint: POST /tasks
    field: title
    kind: required
    value: true
    code: missing
    provider: taskboard47-api
    consumers: [taskboard47-web]
  - id: title-min
    endpoint: POST /tasks
    field: title
    kind: min_length
    value: 1
    code: string_too_short
    provider: taskboard47-api
    consumers: [taskboard47-web]
  - id: title-max
    endpoint: POST /tasks
    field: title
    kind: max_length
    value: 200
    code: string_too_long
    provider: taskboard47-api
    consumers: [taskboard47-web]
```

Prose rules no tool checks: the title length counts after trimming leading and trailing whitespace, so a
whitespace-only title fails `title-min`. `due_date` is null, absent, or a real calendar date `YYYY-MM-DD`
(`2027-02-30` fails, code `value_error`); the web's date picker only produces that form or empty, which it sends as null.

### Errors

`service-python` provider:

```yaml
errors:
  status: 422
  body: {list: detail, field: loc, rule: type, message: msg}
  unlisted: {message: "The task could not be saved. Please try again."}
  shown: {taskboard47-web: fixed}
```

`loc` is `["body", "title"]` or `["body", "due_date"]`; the web maps it by its last part. A 422 naming `title`
shows the web's own message `Enter a title of 1 to 200 characters.` at the title field (`shown: fixed`). `503`
means the database is down. Anything else, a 422 naming another field, a 5xx, another status, a body that is not
the listed JSON, a connection error or a timeout, is treated as unlisted: on submit the web shows `The task could
not be saved. Please try again.` keeping the input; on page load `Tasks could not be loaded. Please try again later.`
The web never shows the API's raw message or a stack trace.

### Timeouts

- web -> API `GET /tasks` (server-side render of `/`): 3 s. On timeout, connection error, 503 or unlisted response,
  the page answers 200 with `Tasks could not be loaded. Please try again later.` and the form.
- web -> API `POST /tasks`: 3 s, no retry (a retry could create the task twice). On failure, `The task could not be
  saved. Please try again.`, input kept. With the 3 s cap a successful submit appears well within the 5 s of AC-001.6.
- API -> Postgres: connect timeout 2 s, statement timeout 2 s, so a task call answers 503 within 3 s when the
  database is down or slow. `/ready` checks the database with a 1 s timeout; it recovers by itself once the database
  answers. The API starts and answers `/health` without a database.

## gitops-app PR

The entry PR (before the components merge) adds the `postgres` resource, `uses: [postgres]` and `replicas: 2` (dev)
on `taskboard47-api`, and `API_URL: http://taskboard47-api` on `taskboard47-web`, then renders. After Argo
reconciles dev: the CloudNativePG cluster `taskboard47-postgres` is healthy, the API pods have `DATABASE_URL`, two API
pods run, the web pod has `API_URL`.

Pins (dev): `taskboard47-api` after its PR merges; `taskboard47-web` after its PR merges, independently. After both:
create a task on `https://taskboard47-web.taskboard47-dev.localhost/`, see it in the list and in `GET /tasks` of
`taskboard47-api.taskboard47-dev.localhost`; delete one API pod and check the task is still listed (AC-001.1); repeated
`GET /tasks` show it exactly once (AC-001.2).
