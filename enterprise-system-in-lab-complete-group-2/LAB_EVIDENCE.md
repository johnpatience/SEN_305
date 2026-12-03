# In-Lab Exercise Evidence

Recorded on 2026-11-30 against MySQL 8.4 using only synthetic laboratory data.

## Migration discipline

The original `requests_app/migrations/0001_initial.py` was not changed.
`requests_app/migrations/0002_sla_due_at_and_resolution.py` was reviewed and
applied successfully.

The inspected MySQL SQL for migration `0002` is:

```sql
ALTER TABLE `requests_app_servicerequest`
    ADD COLUMN `due_at` datetime(6) NULL;
ALTER TABLE `requests_app_servicerequest`
    ADD COLUMN `resolution_summary` longtext NOT NULL;
CREATE INDEX `req_status_due_idx`
    ON `requests_app_servicerequest` (`status`, `due_at`);
```

`SHOW INDEX` confirmed `req_status_due_idx` with `status` as sequence 1 and
`due_at` as sequence 2.

## Task 1: service-level due date

Two synthetic requests were created. Their due dates were two hours and three
days after the chosen starting time. Filtering with a cutoff one day later
returned only `Synthetic request A - due soon`.

The Admin list displays `due_at`. Its overdue filter supports overdue unfinished
requests, requests due in the next 24 hours, and requests with no due date.

## Task 2: resolution summary

The rule is implemented in `ServiceRequest.clean()`, not only in Admin.
Observed `full_clean()` results:

- Resolved without `resolved_at` or a summary: rejected for both fields.
- Closed with `resolved_at` but a whitespace-only summary: rejected.
- Resolved with both required values: accepted.
- Open without resolution data: accepted.

The Admin list displays a shortened resolution summary and the full field is
searchable.

## Task 3: query analysis

Twelve synthetic Task 3 requests were created across Electrical and ICT Support
and the open, assigned, and resolved statuses.

The query for open or assigned Electrical requests, ordered by priority and
creation date, returned seven rows. MySQL reported an index range scan using
`req_cat_status_idx`, followed by a row-ID sort on `priority, created_at`.
The complete generated SQL and `EXPLAIN` output are recorded in `task 3.txt`.

## Automated verification

```text
System check identified no issues (0 silenced).
No changes detected by makemigrations --check --dry-run.
Ran 13 tests in 0.091s.
OK
```

Both `requests_app.0001_initial` and
`requests_app.0002_sla_due_at_and_resolution` are marked as applied.

## Submission details

- Project link: https://github.com/johnpatience/SEN_305.git
- Group name: Group 2
- Group leader: Pam Patriarch Yeipyeng
