---
spec_id: 001-persistent-tasks-in-postgres-with-a-web
title: Persistent tasks in Postgres with a web task list
status: done
priority: P1
shape: gitops-app
---

# 001 — Persistent tasks in Postgres with a web task list

## Problem

The Task API keeps tasks in memory, so every restart, redeploy or second replica loses or splits them: a task recorded today may be gone tomorrow. The web UI is still the template's start page, so people can reach tasks only by calling the API by hand. Moving tasks into a Postgres database of the system and giving the web UI a task list with a create form turns the taskboard into something people can actually use.

## Stories

As a taskboard user, I want the tasks I record to survive restarts and redeploys of the system, so that I can rely on the list as my record of what to do.
**Repos:** taskboard47-api, taskboard47-gitops

As a taskboard user, I want to see all tasks on the web UI's start page, so that I do not need an API client to know what is open.
**Repos:** taskboard47-web, taskboard47-api, taskboard47-gitops

As a taskboard user, I want to create a task with a title and an optional due date in the web UI, so that I can record work without calling the API by hand.
**Repos:** taskboard47-web, taskboard47-api

## Acceptance criteria

- **AC-001.1** Given tasks were created through `POST /tasks` of the API, when the API is restarted or redeployed (all its instances replaced), then `GET /tasks` answers 200 with every one of those tasks, each with the same `id`, `title` and `due_date` as before, in creation order.
- **AC-001.2** Given the API runs with 2 instances, when a task is created through one request, then every following `GET /tasks`, whichever instance answers it, contains that task exactly once.
- **AC-001.3** Given the API's task interface (`POST /tasks` answering 201 with `id`, `title`, `due_date`; `GET /tasks` answering 200 with all tasks in creation order; 422 naming `title` or `due_date` for invalid input), when tasks are kept in the database, then every request answers exactly as before. (guard)
- **AC-001.4** Given tasks exist, when a user opens the web UI's start page `/`, then it shows a list with one entry per task in creation order, each showing its title and its due date as `YYYY-MM-DD`, or `No due date` when it has none.
- **AC-001.5** Given no task exists, when a user opens the start page `/`, then it shows the text `No tasks yet` instead of a list, together with the create form.
- **AC-001.6** Given the start page is open, when a user enters a title (1 to 200 characters after trimming) and optionally picks a due date, and submits the form, then within 5 seconds the new task appears as the last entry of the list without a full page reload, the form fields are cleared, and `GET /tasks` of the API contains the task.
- **AC-001.7** Given the start page is open, when a user submits the form with an empty or whitespace-only title or a title longer than 200 characters, then the page shows the message `Enter a title of 1 to 200 characters.` next to the title field, keeps what was typed, and no task is created.
- **AC-001.8** Given the database or the API cannot be reached, when a user opens the start page or submits the form, then the page shows `Tasks could not be loaded. Please try again later.` (on opening) or `The task could not be saved. Please try again.` (on submit, keeping what was typed) instead of failing, while the API answers `GET /tasks` and `POST /tasks` with 503 and reports not ready on its readiness check.

## Non-goals

- Changing, completing or deleting tasks.
- Users, login, ownership or per-user task lists; access control stays a follow-up spec (as decided for the API's in-memory task spec).
- Filtering, search, sorting options or pagination of the list.
- Moving tasks held in memory by the running API into the database: they are not carried over.
- Database backups and restore (`backup:`); a follow-up when the data matters in staging and prod.

## Assumptions

- **A1** The system gets one Postgres database declared in this repo, used only by the API; the web never talks to the database, only to the API (other option: the web reads the database directly; affects AC-001.1, AC-001.4).
- **A2** The web reaches the API inside each environment through system wiring, and the browser talks only to the web, which forwards to the API (other option: the browser calls the exposed API directly, which needs CORS; affects AC-001.4, AC-001.6, AC-001.8).
- **A3** The API's task interface, field names, limits and error codes stay exactly as in its in-memory task spec; only the storage changes (other option: version the interface, e.g. `/v1/tasks`; affects AC-001.3).
- **A4** Its old "restart empties the list" behaviour is replaced by AC-001.1; the API's component spec derived from the plan supersedes that criterion (other option: none, persistence is the request; affects AC-001.1).
- **A5** Tasks held in memory by the API at the switch are dropped, not migrated; they are lost on every restart today anyway (other option: export and import them once; affects AC-001.1).
- **A6** Task list and create form are on the web's start page `/`, replacing the template content (other option: a separate page `/tasks`; affects AC-001.4 to AC-001.8).
- **A7** The form checks the title in the browser with the API's rule (1 to 200 characters after trimming) and also shows the API's 422 error on the title field; the due date comes from a date picker, so it is always `YYYY-MM-DD` or empty (other option: validation only by the API; affects AC-001.6, AC-001.7).
- **A8** Due dates are shown as `YYYY-MM-DD`, as the API returns them (other option: localized dates; affects AC-001.4).
- **A9** Without a database the API answers 503 on the task endpoints and is not ready, so it receives no traffic until the database is back; it still starts (other option: refuse to start; affects AC-001.8).
- **A10** The web UI and the API stay reachable without login, like the API today (other option: protect the web behind a login; affects AC-001.4 to AC-001.8).
- **A11** The feature applies to every environment the components run in; the database runs inside the cluster through the platform's operator, with no paid service (other option: a managed database service; affects AC-001.1, AC-001.2).

## Open questions

## Changelog

- 2026-12-15 created
- 2026-12-15 priority P1 proposed: P1: normal bug or feature
- 2026-12-15 approved
- 2026-12-15 building
- 2026-12-15 done
