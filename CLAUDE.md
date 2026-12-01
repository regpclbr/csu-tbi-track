# CSU-TBI Track — rules for Claude

"CSU-TBI Track: A RAG-Based System for Activity and Document Monitoring of Technology
Business Incubator" is a capstone project. Work as a careful senior Django developer. The
owner is a student, so explain important decisions briefly and keep the code simple and readable.

## Sources of truth
- `docs/erd.png` is the final ERD: table names, field names, types and relationships.
  If anything in the ERD is unclear or contradicts itself, **stop and ask**. Don't guess.
- `docs/ASSUMPTIONS.md` lists every assumption. If a requirement is missing, state your
  assumption and add it there instead of silently deciding.
- Questions still waiting for NAVIGATU / the TBI live ONLY in "Open questions for NAVIGATU" at the end of this file (one
  line each). A change that raises a new question adds a line there (and "(open question, CLAUDE.md)" in its ASSUMPTIONS
  item); an answered one is removed there and its marker removed in ASSUMPTIONS. Never recreate a separate questions file in `docs/` (the old one was removed on 2026-11-25).

## Tech stack (fixed, don't change it)
- PostgreSQL + pgvector in Docker (`docker-compose.yml`)
- Django (latest stable, currently 6.1), Python 3.12 (venv in `.venv`)
- Django-Q2 with the database as broker (no Redis)
- Gemini Flash for answers, Gemini embedding model for embeddings, via `google-genai`.
  Keys come from environment variables only.
- WeasyPrint for PDFs, openpyxl for Excel
- Local file storage for uploads (`MEDIA_ROOT`)
- Local Django login now; Navigatu SSO is a later phase
- Frontend: Django Templates, HTMX, Alpine.js, Tailwind CSS v4 (standalone CLI, no Node.js). Built phase by
  phase (F1–F6 done); see "Frontend" below.

## Apps
`accounts`, `activities`, `registrations`, `documents`, `certificates`, `reports`,
`assistant`, `notifications`, `approvals` (submissions to the Director, the inbox, work assignments;
ASSUMPTIONS 437). The report generator and paper sheets live in `reports` (ASSUMPTIONS 442-445). The project package is `config`.
`startups` is an EMPTY shell kept only for its migrations (the last drops STARTUP): the startup portal, the Navigatu sync
and the Startups pages were removed (ASSUMPTIONS 458; a Chapter 5 recommendation only). Never add code there.

## Model decisions
- TBI_MEMBER is the custom user model (`AUTH_USER_MODEL = "accounts.TBIMember"`, email login,
  unique). There is no STARTUP model any more (ASSUMPTIONS 458).
- `AUTH_USER_MODEL` must be set before the first full `migrate`.
- TBI_MEMBER has no PermissionsMixin. `is_staff` is a property: True only when
  `role.can_manage_users` (System Administrator). Passwords use Django's `password` field.
- `assistant/migrations/0001_enable_pgvector.py` enables the `vector` extension. Don't move it
  to `accounts`: accounts/0001 must create TBI_MEMBER (admin/auth depend on it).
- Embedding size lives only in `settings.EMBEDDING_DIMENSIONS` (768).
- Use `PROTECT` on foreign keys to lookup tables, signatories and templates. Never delete
  those rows; deactivate them (`is_active = False`) where the table has `is_active`.
- ROLE, ACTIVITY_STATUS, DOCUMENT_STATUS have fixed names the code relies on and no `is_active`.
- Django admin: ACTIVITY_STATUS, DOCUMENT_STATUS are view only; ACTIVITY_TYPE, DOCUMENT_TYPE
  editable but never deleted; ROLE only its four flags (through
  `accounts.services.update_role_permissions`, which keeps at least one active System Administrator and refuses
  can_manage_users together with can_create_activity, can_approve_documents or can_manage_signatories: `check_role_flags`,
  separation of duties; can_approve_certificates IS allowed with can_manage_users, ASSUMPTIONS 361, 418).
- ROLE.can_approve_documents (ASSUMPTIONS 344): approve/return documents. Migration accounts/0004 gave it to "Director"
  only; `seed_data` sets it only when creating a role (never re-applied). The System Administrator switches it in the
  Admin Console roles screen (`set_role_document_approval`) or the Django admin; no last-approver guard, only a warning.
- The role "Admin" is "System Administrator" (`Role.SYSTEM_ADMINISTRATOR`, migration accounts/0003): manages users, never
  creates activities (ASSUMPTIONS 85, 339). Never look a role up by name for a permission; use the flags. In the Django
  admin, activity data is view only without can_create_activity (`accounts.admin.ActivityDataAdminMixin`). Account and
  role changes are logged on `accounts.audit` (who, to whom / which role, old -> new; never passwords; ASSUMPTIONS 340).
- PARTICIPANT_CATEGORY is Admin-managed master data (no `is_active`): seeded names from
  `accounts/seed.py` can't be renamed/deleted; added ones can be renamed and deleted while unused.
  Names are unique ignoring case/outer spaces. Never assume a fixed number of categories.
- An activity has ONE OR MORE participant categories: `Activity.participant_categories`, a
  many-to-many through ACTIVITY_PARTICIPANT_CATEGORY (ERD change in the Step 4 review). Change
  them only through `update_activity` (one audit row "Participant Categories"). Per-category
  counts can exceed the total: always count distinct activities (filter with EXISTS, not a join).
- Checklist and Document Repository must use `Document.objects.activity_documents()`
  (excludes certificate files, i.e. `related_certificate` set).
- Primary keys and table names follow the ERD (`activity_id`, `db_table = "activity"`).
- Activities are never deleted by normal users (status changes instead). The ONE exception (ASSUMPTIONS 389):
  `activities.deletion.delete_activity` with `can_delete_activities` (System Administrator), refused by
  `deletion_refused_reason` (Issued certificate, Approved certificate evidence, cited document; approved activity documents
  are deleted with it and counted in the dialog and ACTIVITY_DELETION.counts, ASSUMPTIONS 432), title typed to confirm;
  one transaction, files removed on commit, an ACTIVITY_DELETION record (no FK to the activity) + `activities.audit`.
  The audit log stays append-only except `ActivityAuditLog.objects.delete_for_deleted_activity` (only there).
  Certificate numbers come from CERTIFICATE_NUMBER_SEQUENCE (never reused, also after undo attendance).
- ACTIVITY.evaluation_deadline is OPTIONAL (ASSUMPTIONS 423, migration activities/0011): empty = the evaluation stays open.
  ACTIVITY.evaluation_closed_by_hand (ASSUMPTIONS 452, activities/0016): changed ONLY by
  `activities.services.set_evaluation_closed_by_hand` (Ongoing / Conducted, History "Evaluation"; Evaluation tab switch).
  Every "closed" check goes through `registrations.services.evaluation_has_closed()` / `evaluation_open_q()` (the deadline
  OR closed by hand; never compare the columns yourself); "No evaluation = no certificate" is unchanged ("Waiting for evaluation" forever).
- ACTIVITY has `start_time` / `end_time` (Manila, nullable only for old rows the migration could not read; both or
  neither; one-day: end after start), no `time_schedule` (ASSUMPTIONS 345). Display only through
  `activities.formatting.format_time_range()` (filter `time_range`): "8:00 AM – 5:00 PM" or "Time not set".
- ACTIVITY_AUDIT_LOG.changed_by empty = System (automatic status change, certificates created automatically); show it
  with `formatting.changed_by_name()`. Certificate rows in History use the label "Certificates"
  (`activities.services.write_certificate_history`).
- Certificate status: created by the System → Generated ("Waiting for approval") → Approved (by the System, in the name of
  the member who approved the ACTIVITY, once ready; ASSUMPTIONS 369) → Issued; Approved → Generated only when the
  activity's approval is cancelled or its design / signatory / text changes; Issued stays Issued (a reissue keeps the
  status, ASSUMPTIONS 364).
  Change it only through `certificates.services.set_certificate_status()`, which enforces the rules (ASSUMPTIONS 357).
  CERTIFICATE has `approved_by` / `approved_at` / `send_failed_at` / `reissued_at`, `left_signatory` / `right_signatory`,
  `left_signatory_title` / `right_signatory_title` (the titles printed, ASSUMPTIONS 365), `render_failed_at` /
  `render_error` (plain words, ASSUMPTIONS 368), `certificate_text` (the wording printed, ASSUMPTIONS 370) (no review,
  sign-off, VP or Director columns).
- ACTIVITY has `certificates_approved_by` / `certificates_approved_at` (ASSUMPTIONS 369): the one approval of the activity's
  certificates. Set / cleared ONLY by `certificates.services.approve_activity_certificates` / `cancel_certificate_approval`
  (never `update_activity`, the form or the admin). ACTIVITY `certificates_prepared_by` / `certificates_prepared_at`
  (ASSUMPTIONS 420, migration activities/0010): "Prepare the certificates now", set ONLY by
  `certificates.services.prepare_activity_certificates` (once; never cleared).
- CERTIFICATE_TEXT (ASSUMPTIONS 370): the wording (title, line before the name, main sentence, closing line) per type
  (participation / appreciation); `activity` empty = the default; versioned (`is_current`; a row a certificate uses never
  changes). Changed only through `save_default_text`, `save_activity_text`, `use_default_text`. 34 tables (ASSUMPTIONS 389,
  390: POSITION, ACTIVITY_DELETION, CERTIFICATE_NUMBER_SEQUENCE).
- ROLE.can_approve_certificates (ASSUMPTIONS 357, 361, 388, 421, 431): approve certificates (also before Conducted, 420), reissue,
  the default certificate text and CHOOSING an activity's signatories and their titles (431: "Only the Director chooses who
  signs.", `certificates.services.require_signatory_choice`). **Seed: the Director only** (421; NAVIGATU: "the Director reviews and approves the
  certificates"); no data migration (existing databases: switched off per role in Admin Console → Roles; migration
  accounts/0006 had given it to Director, both Project Heads and System Administrator). Seed only on create, roles screen
  switch `set_role_certificate_approval`, no last-approver guard, still ALLOWED together with can_manage_users. It does
  NOT manage signatories or signature images (418). Retry a failed PDF = can_create_activity OR can_approve_certificates
  (`services.RETRY_PERMISSIONS`); signature images also for can_create_activity (`views.SIGNATURE_IMAGE_PERMISSIONS`).
- ROLE.can_manage_signatories (ASSUMPTIONS 418, NAVIGATU: only the TBI Director): the signatory list, signature images
  (new versions), "Remove white background", deactivate, the defaults, the Signatories page, the tab's signature upload
  and "Add a person" (tab and activity form), the signatory JSON API. Migrations accounts/0009 (column) + 0010 (guarded
  data step: the role named "Director" only, skipped if it manages users); seed Director only, on create only; roles
  screen switch `set_role_signatory_management` (audit line, amber note when nobody active has it, no last-member
  guard); NEVER together with can_manage_users (`check_role_flags`).
- Roles (seed defaults, ASSUMPTIONS 388, 418, 421, 437; flags are switched per role, never checked by name):

  | Role | can_create_activity | can_manage_users | can_approve_documents | can_approve_certificates | can_delete_activities | can_manage_signatories | can_assign_work |
  |---|---|---|---|---|---|---|---|
  | Director | ✓ | – | ✓ | ✓ | – | ✓ | ✓ |
  | Incubation Project Head | ✓ | – | – | – | – | – | – |
  | Community Development Head | ✓ | – | – | – | – | – | – |
  | Admin Staff | ✓ | – | – | – | – | – | – |
  | System Administrator | – | ✓ | – | – | ✓ | – (never with can_manage_users) | – (never with can_manage_users) |

  ROLE.can_assign_work (ASSUMPTIONS 437): migrations accounts/0011 (column) + 0012 (guarded data step: "Director" only,
  skipped if it manages users); seed Director only, on create only; roles screen switch `set_role_work_assignment`
  (amber note when nobody active has it); NEVER together with can_manage_users (`check_role_flags`). Assigning also needs
  the flag of the work itself. An assignment gives permission for ONE object, never a role change (see Approvals).

  `seed_data` sets every flag except can_manage_users only when it creates a role (re-applies can_manage_users).
  Roles screen switches: can_create_activity (`set_role_activity_creation`), can_approve_documents, can_approve_certificates,
  can_manage_signatories (`set_role_signatory_management`, ASSUMPTIONS 418), can_delete_activities
  (`set_role_activity_deletion`; allowed with can_manage_users, ASSUMPTIONS 389) (toast + `accounts.audit`, amber note
  when no active member has the flag). Tests' "cannot" checks use the test-only role
  `conftest.VIEW_ONLY_ROLE` ("View Only (test)", fixture `view_only`), never Admin Staff.
- `Role.DIRECTOR` ("Director") is used only to choose who is told (`notifications.services.active_directors`: the
  new-activity notification `notify_directors_of_new_activity` and the Draft creation-document reminders, ASSUMPTIONS 417),
  never for a permission. Certificate notifications use FLAGS instead: `certificate_reviewers()` = active members with
  can_approve_certificates (ASSUMPTIONS 421): "ready for your review" (`notify_certificate_reviewers`, type
  `certificates_prepared`, item 420, never the preparer) and "waiting for your approval" (`notify_certificates_waiting`,
  type `certificates_waiting`, once per activity when the System first creates certificates for a not-approved activity).
- CERTIFICATE_SIGNATORY is a list of people (ASSUMPTIONS 363): name, free-text position, nullable signature image,
  is_active, `default_slot` (left/right, one per slot: who a new activity starts with), `previous_version` (the row it
  replaced, ASSUMPTIONS 367). A row a certificate uses never changes: a new image or a name/position edit is a NEW row
  (`services._new_version`) that every activity on ANY older version moves to; Issued certificates keep the old row.
  The list itself (add, edit, images, deactivate, defaults) is changed only with can_manage_signatories (ASSUMPTIONS 418).
  ACTIVITY_SIGNATORY (activity, signatory, slot left/right, `position_on_certificate` = optional "Title on this
  certificate"; one per slot, never the same person twice, never emptied) is changed only through
  `set_activity_signatory` / `set_activity_signatories` / `use_current_version` (can_approve_certificates ONLY, ASSUMPTIONS
  431: `require_signatory_choice`, also `save_new_activity` when a choice comes with "Prepare the certificates now"; everyone
  else sees the slots read only and gets the defaults) and `assign_default_signatories` / `fill_empty_slots_from_defaults` (System).
  Approval is refused until both images are there.
- File path columns use `max_length=255`.
- Activity budget (ASSUMPTIONS 433; already approved on paper in the Activity Design, NO approval in the system):
  FUND_SOURCE (RAF/IGF/TRF/BRF; TRF = "Trust Fund", ASSUMPTIONS 451) and BUDGET_CATEGORY are Django-admin lists (never deleted); BUDGET_LINE rows and
  ACTIVITY.fund_source (required when creating, never cleared; old rows "Not set") / fund_account. All rules in
  `activities/budget.py` (`clean_lines`, `line_total` = quantity × days × unit price half-up, Decimal only, at most 2
  decimal places for quantity and price, `save_lines`). ACTIVITY.budget_amount = the grand total, written ONLY by
  `save_lines` (a typed budget_amount is refused: `BUDGET_TYPED`). Lines go through create/update_activity as
  `budget_lines` (History "Budget", "Budget Amount", "Fund Source", "Fund Account"). Display: `budget_summary` /
  `budget_table` (the Activity Report's Running Budget, Prompt 6). 39 tables (ASSUMPTIONS 434).
  The form's lines are a list, not a table (ASSUMPTIONS 436): one grid row from 52rem of card width, labelled cards below;
  never a min-width table that scrolls (it hid "Remove").
- Attendance per day (ASSUMPTIONS 434, replaces 111): ATTENDANCE_DAY (registration, day, checked_in_at, method qr / staff,
  email / wet_signature ONLY on rows copied by migration registrations/0012, marked_by nullable; unique (registration,
  day)) is written ONLY by `registrations/attendance.py`. `REGISTRATION.attendance_confirmed` = attended at least one day,
  kept in step there (`_sync_attended`, parity test); every other module reads the flag. PARTICIPANT_SIGNATURE (one per
  registration: draw / upload / typed, `deleted_at`) only through `registrations/signatures.py`. REGISTRATION
  `registration_source` (online / walk_in; "portal" became "online" in registrations/0015, ASSUMPTIONS 458) and `cancelled_at` ("Will not attend"). No confirmation_method,
  attendance_marked_at / _by columns any more.
- Participant photos (ASSUMPTIONS 435): EVALUATION_ATTACHMENT (submission FK CASCADE, file_path, file_name = display only,
  file_size_kb, content_type jpeg / png / pdf, use_in_reports default False, marked_by / marked_at = the latest tick or
  untick, uploaded_at) is written ONLY by `registrations/evaluation_photos.py` (`submit_evaluation(..., attachments=)`,
  `set_use_in_reports`, can_create_activity). NOT a DOCUMENT (never checklist, payment packet, AI index). Reports and the AI
  may use ONLY `evaluation_photos.photos_for_reports()` (ticked files). Files removed on commit by a post_delete receiver
  (`RegistrationsConfig.ready`). 40 tables.

## Login and permissions
- Check permissions only with `accounts/permissions.py`: `permission_required(Permission.X)` /
  `staff_login_required` on views, `require_permission()` in services. Never rely on hiding a button.
  Work assignments (ASSUMPTIONS 437): where an assignment may stand in for a flag, use the object versions
  `has_permission_for` / `require_permission_for(member, Permission.X, obj)` / `require_any_permission_for` and
  `object_permission_required(Permission.X, loader)` on views (`OBJECT_KINDS`: which assignment kind gives which flag on
  which object; signatory choice = kind `signatory_choice`). They record "on behalf of" (`acting_on_behalf_of`), which
  History (`ACTIVITY_AUDIT_LOG.on_behalf_of`) and SUBMISSION_EVENT read; never pass it by hand.
- `Permission.CREATE_ACTIVITY` (create/edit activities), `Permission.MANAGE_USERS` (Admin Console:
  users, roles, master data, certificate design), `Permission.APPROVE_DOCUMENTS` (approve/return documents),
  `Permission.APPROVE_CERTIFICATES` (approve and reissue certificates), `Permission.MANAGE_SIGNATORIES` (the signatory list,
  its images and defaults; ASSUMPTIONS 418), `Permission.DELETE_ACTIVITIES`.
  Either of several flags: `has_any_permission` / `require_any_permission`.
- My profile (`/accounts/profile/`, the sidebar name card, ASSUMPTIONS 390): own account only, `update_own_profile`
  (name, position) and `change_own_password` (validators, 10 wrong tries/hour, stays signed in, confirmation email).
  POSITION is a displayed job title only, NEVER a permission; managed in Admin Console → Positions (never deleted).
  It is also the official title printed under "Prepared by" on generated reports and forms (ASSUMPTIONS 429; NO
  position_title column): the member sets it on My profile, the System Administrator on the Members screen
  (`accounts.services.set_member_position`, same choices, `accounts.audit` with IDs only).
- Member changes go through `accounts/services.py` (guardrails: no self-deactivation, at least one
  active Admin, never delete). Never log passwords; temporary passwords live only in the email. The invitation links to
  `SITE_URL` + `/accounts/login/`; if it cannot be emailed the member is not created (`INVITATION_NOT_SENT`, ASSUMPTIONS 371).
- `/api/` URLs (`config.json.is_api_path`) answer in JSON: 401 `{"error": "Login required."}` (never a
  redirect), 403 during the first-sign-in password change, 404/500 via `config.views` handlers.
  HTML URLs keep redirecting to the login page.
- Password resets: Admin `reset_member_password` (new temporary password by email, must change it)
  and Django's self-service "forgot password" (`/accounts/password/forgot/`, one-time link, 1 hour,
  rate limited by `password_reset_allowed()`: 5 per email, 20 per IP per hour, same page when limited).
- Sessions: 8 hours, end when the browser closes; secure cookies when DEBUG is off (HTTPS needed).
- Uploaded files are never served from `/media/` (not even in DEBUG). Documents are downloaded only
  through `documents.views.download_document` (active staff login, always an attachment); certificate PDFs,
  evidence and template/signature images only through the views in `certificates/views.py`; participant photos only through `registrations:evaluation_photo` /
  `evaluation_photo_download` (can_create_activity, ASSUMPTIONS 435).

## Activities
- Every activity change goes through `activities/services.py` (create, update, change_status,
  add/remove resource person), also from the Django admin and the demo seed. The edit form's "Who signs the
  certificates" goes in the same call (`signatories=` on `update_activity`; ASSUMPTIONS 365; only with
  can_approve_certificates, else the form passes None and shows them read only, 431). The NEW form has the
  optional, unticked "Prepare the certificates now" instead (ASSUMPTIONS 420, `activities/_prepare_certificates.html`,
  `pages.prepare_section`): ticked = `signatories=`, `certificate_texts=` and `prepare_certificates=True` on
  `create_activity` / `create_activity_with_documents` (same transaction); not ticked = the defaults (the service drops
  `signatories` / `certificate_texts`, the form does not validate them: `signatories_used`). Never call
  `Activity.objects.create()` / `.save()` directly for user edits: the audit log would be skipped.
- Moves: Draft→Scheduled→Ongoing→Conducted, plus Scheduled→Draft when nobody has registered. Conducted is final and
  read-only. Staff move by hand (`change_status`); the system also moves Scheduled→Ongoing at the start and
  Ongoing→Conducted after the end once attendance exists (`automatic_next_status`, `apply_automatic_statuses`,
  `refresh_status`; same `_move_status` code, SKIP LOCKED, audit row by System; ASSUMPTIONS 66, 346). They run every
  `ACTIVITY_STATUS_INTERVAL_MINUTES` (`activities.tasks.run_activity_automation`) and on activity page / list loads.
  Page loads only change statuses, never send emails. Draft is never touched. `activity_start_end()` = the moments.
  Every move to Conducted also creates the certificates (`certificates.services.auto_generate_certificates`, never blocks
  the move; ASSUMPTIONS 362).
- The audit log is append-only (enforced in the model). Format values only with
  `activities.formatting.format_audit_value()`.
- The activity PAGE form types dates and times (ASSUMPTIONS 422): `activities/typed_fields.py` (TypedDateField "June 5, 2026"
  / ISO / 06/05/2026; TypedTimeField hh:mm + `<name>_period` AM/PM; TypedDateTimeField `<name>` + `<name>_time` +
  `<name>_period`), `components/typed_datetime.html`, `static/js/typed_dates.js` (helps typing only; ASSUMPTIONS 432:
  nothing rewritten while typing except the colon after 4 digits, tidied on leaving (`tidyTime`), AM/PM changed only by a
  typed a/p or a 24-hour time; opt-in `activities/tests/test_typed_time_browser.py`). The JSON API keeps ISO.
  Tests posting the page form use `conftest.typed_schedule_fields(values)`.
- Creating: start_date not before today and registration_deadline not in the past (Manila time).
  Editing: those checks apply only to fields being changed. Only tests/demo pass `now=`.
- Offer status choices with `allowed_next_statuses()`; change status only with `change_status()` (or the automatic moves).
- "Needs attention" = `activities/attention.py` only (`activity_attention` for the page, `attention_counts` /
  `attention_items` for the list, one shared item function, fixed queries, parity test; existing rules only, ASSUMPTIONS
  347, 356: ended with nobody registered, attendance marked after the evaluation closed).
- Activities list default sort "Grouped (recommended)" (`GROUPED_SORT`, page only; the API keeps `DEFAULT_SORT`):
  `services.grouped_activities()` + `activity_group()` (Happening now = `is_happening_now()` = `happening_now()`, Needs
  follow-up, Upcoming, Drafts, Past; only Past paginated, month headings in `pages.grouped_sections`). Follow-up quick
  actions: "Mark attendance" / "Mark as Conducted" (`change_status` with `next=list`), only with can_create_activity
  (ASSUMPTIONS 353). Plain sorts break ties in their own direction (start time, then ID).
- HTMX filter forms (`form[hx-push-url]`) keep Back / Forward right through the `htmx:afterSettle` handler in
  `templates/base.html` (writes current values into attributes; browser test `config/tests/test_history_browser.py`).
- Registration state is calculated, never stored: `registered_count()`, `slots_remaining()`,
  `is_registration_open()` in activities/services.py (Step 5 must reuse them).
- "Open for registration" = `open_for_registration()` (Scheduled, deadline, slots AND a registration form): the one query
  behind the Activities card/preset, the dashboard KPI and `/register/` (`open_activities()`) (ASSUMPTIONS 77).
- Close / reopen registration by hand (ASSUMPTIONS 427): `ACTIVITY.registration_closed_by_hand`, changed ONLY by
  `activities.services.set_registration_closed_by_hand` (can_create_activity, Scheduled only, History row "Registration");
  read by `is_registration_open`, `open_for_registration` and `registration_closed_reason` ("Registration was closed by the
  TBI.", `REGISTRATION_CLOSED_BY_TBI`, right after the status check). The deadline / slots / status / form rules stay on top.
  Share card switch (`registration_switch`, `activities:registration_switch`); nothing in Needs attention.
- ACTIVITY.objectives (ASSUMPTIONS 428): optional, one per line, tidied by `services.clean_objectives` (max 5000), through
  create/update_activity (History "Objectives"); displayed only via `services.objective_lines` (Overview list, API detail).
- Activities list cards: "Activities in total" is plain; the other three open a dialog (`components/modal.html` remote,
  `activities:card_dialog`, `pages.card_dialog` → `services.preset_list`, max 50) and never filter the list. Card number,
  dialog and the list's `?preset=` ("Show all in the list" only) all come from `preset_activities()` (ASSUMPTIONS 341).

## Registrations and evaluations
- All rules live in `registrations/services.py`: forms (`create_form`, field edits, locked once
  submitted), `validate_answers` (the only answer check), `register` (locks the activity row;
  reuses `is_registration_open`; `clean_registrant` = the fixed fields, shared with walk-ins), `set_attendance` (ONE DAY,
  `day=`, method "staff", optional `signature=` from the staff device; delegates to `attendance.mark_by_staff`; undoing
  someone's LAST day keeps the old undo rules; logged on `registrations.audit` with IDs only; `attendance_closed_reason` =
  "Attendance opens when …"), evaluation links and `submit_evaluation`.
- QR check-in (ASSUMPTIONS 434): `/checkin/<id>/` (`registrations/checkin_views.py`), `attendance.checkin_state()` is the
  one rule (each activity day, `PARTICIPANT_CHECKIN_EARLY_MINUTES` (60) before start_time to `PARTICIPANT_CHECKIN_LATE_MINUTES`
  (60) AFTER start_time (ASSUMPTIONS 454; then "Check-in for today closed at …, ask the TBI staff", `CHECKIN_CLOSED_TODAY`),
  Manila; Scheduled or Ongoing), `check_in` (one per person per day, "Already checked in today at …", signature step when none), walk-ins
  `register_walk_in` (even when registration is closed, no slot limit, same email refused), `guard_checkin` on every POST
  (rate limits per IP / email, honeypot), the check-in email task `run_send_checkin_email` (never blocks). Share card
  "Attendance check-in" + `registrations:checkin_poster`.
- Signatures (ASSUMPTIONS 434): REQUIRED at every public pre-registration entry point (they pass `signature=` to
  `register`, None = not asked: admin, demo, tests), at check-in without one and for walk-ins; `signatures.clean_signature`
  is the one check (draw PNG data URL, upload JPG/PNG by name and content, typed + confirm; re-encoded by Pillow); never
  served from /media/ (`registrations:signature_image`, staff). Retention: `signatures.purge_signatures` (daily 7:45,
  command `purge_participant_signatures`): 1 year after the end, or once Conducted with Approved Attendance Sheet,
  Confirmation of Attendance and Activity Report whose two forms are newer than `signatures.last_change`.
- "I can no longer attend" (ASSUMPTIONS 434): signed link `/registration/cancel/<token>/` in the confirmation email; GET
  only shows, POST cancels (`cancel_registration`) or restores (`restore_registration`); rule `cancellation_state`.
  `registered_count()` (and `open_for_registration`) leave cancelled rows out. Reports: `reports.metrics.COUNTED`
  (ASSUMPTIONS 440): a cancelled registration is NOT registered (rate, mix, Needs attention too) unless the person came
  anyway; walk-ins count; "Cancelled: N" shown separately.
- Generated forms (ASSUMPTIONS 434): `registrations/attendance_forms.py` ("ATTENDANCE" one sheet per day, "CONFIRMATION
  OF ATTENDANCE" without walk-ins; Prepared by + POSITION, form code, footer note, placeholder header), saved through
  `upload_document` as approved copies (Attendance Sheet / Confirmation of Attendance types); Documents tab payment
  group buttons (can_create_activity). General-link requests are recorded on the matching registrations only
  (`evaluation_link_requested_at`, `evaluation_link_request_result`), the last email's `evaluation_link_delivery`
  (sent / printed_dev / printed_demo) by `deliver_evaluation_link`; the Evaluation tab shows them
  (`pages.link_requests`). An email that matches nobody is never stored (ASSUMPTIONS 354).
- One participant's evaluation answers (with the name) only for can_create_activity (`INDIVIDUAL_EVALUATION_PERMISSION`,
  `evaluation_answers`; ASSUMPTIONS 402). Everyone else gets the evaluation summary without names (ASSUMPTIONS 401).
- Evaluation links: sent only through `deliver_evaluation_link` (row lock, sets `evaluation_link_sent_at` or `_failed_at`,
  one clears the other). First send is automatic, once per attendee, inside the 5-minute job
  (`send_automatic_evaluation_links` / `automatic_link_activities`: evaluation form + open window AND Conducted, or Ongoing
  from `automatic_link_moment()` = end - `EVALUATION_LINK_HOURS_BEFORE_END` (3) h, no end time = 23:59 of the end date,
  NOT `activity_start_end()`'s 00:00; ASSUMPTIONS 419); people marked later get theirs on the next run; failures are never
  retried automatically; staff resend with `send_evaluation_links(..., registration_ids=None)` (ASSUMPTIONS 348). Each run
  that sent links writes one History row by System ("Evaluation Links": "Sent automatically to N attendees",
  `write_evaluation_link_history`); the Evaluation tab's green note reads only those (`automatic_link_sends`,
  `pages.automatic_send_notice`): staff resends are never counted as automatic.
- REGISTRATION.designation (Designation / Position) and office_agency (Office / Agency) (ASSUMPTIONS 426): fixed columns,
  required for every NEW registration by `register()` (max 255; public page + API, walk-ins); their labels are
  RESERVED for form fields. Older
  rows: office_agency copied from "Affiliation / Organization" (migration registrations/0010), designation empty. Shown on
  the Registrations tab, the detail, the attendance sheet and the form preview. No "Affiliation / Organization" default
  field any more (seed); tests' `defaults` fixture adds a test-only one (`registrations/tests/conftest.OLD_FIELD`) and
  registering in tests needs `FIXED` (`designation`, `office_agency`).
- REGISTRATION.participant_category must be one of the activity's categories (auto when only one); the forms use
  `components/category_choice.html` (one category: a preselected radio; several: required, no default).
- Options and checkbox answers are JSON lists. Evaluation links are signed (django.core.signing),
  never "type your email". Public pages never show who registered.
- Default form fields are placeholders (validate with the TBI); `seed_data` creates them once.
- Public JSON lives under `/api/` (`/api/register/<id>/`, `/api/evaluate/<token>/`). The page URLs `/register/<id>/`, `/evaluate/<token>/` are the HTML pages (phase F3); emails always link to the page URLs.
- Registration emails (confirmation, evaluation links) are Django-Q2 tasks (`registrations/tasks.py`,
  queued via `queue_confirmation` / `queue_evaluation_link`) or run inside the 5-minute job; never send them inside the request.
- The public registration view calls `guard_public_registration()` (rate limit per IP and per email,
  honeypot field `website`) before `register()`; the service itself is never rate limited.
- An evaluation link that is submitted or past its window shows only the closed reason.
- Evaluation photos (ASSUMPTIONS 435): optional, on the personal evaluation page's REVIEW step only (inside the "Confirm and
  submit" form; the JSON API stays text only). Up to `EVALUATION_PHOTO_MAX_FILES` (5), `EVALUATION_PHOTO_MAX_MB` (10) each,
  JPG / PNG / PDF by name and content; photos re-encoded by Pillow (upright, no EXIF / GPS, long side
  `EVALUATION_PHOTO_MAX_SIDE`), PDFs stored as they are; `evaluation-photos/activity-<id>/<random>.<ext>`. A refused file =
  the review step again with the reason (nothing saved). Evaluation tab card "Participant photos"
  (`pages.participant_photos`): the count for everyone, files / larger view / Download / "Use in reports" (HTMX, OOB
  `#photos-summary`) for can_create_activity. No retention job yet (open question below).
- Privacy notice (ASSUMPTIONS 394; retention wording 414): `/privacy/` + `public/_privacy_consent.html` (required checkbox `privacy_consent`) on the
  public registration page, the QR walk-in, the staff "Add a walk-in" and the evaluation review step. The one rule is
  `services.check_privacy_consent`, called by every public entry point (HTML, `/api/register/`, `/api/evaluate/`, the walk-in
  pages) before `register()` / `submit_evaluation()`; the services themselves never ask. Nothing is stored (no column).
- "Open for registration" lists use `open_activities()` + `public_activity_summary()` (public
  `/api/activities/open/`); never a second rule.
- Shared links start with `SITE_URL`, never the request's Host: `registration_page_url()`, `evaluation_request_url()`,
  `evaluation_link()`. The Share card (`activities/share.py`: Scheduled = registration link, Open/Closed; Ongoing/Conducted =
  evaluation link while open; Draft = none) and its QR codes (`activities:qr_code`, segno PNG, staff login, 404 for any link
  the card does not show) (ASSUMPTIONS 331–337).
- General evaluation link `/evaluation/<id>/` (one per activity): the email used to register → `request_evaluation_link()`
  queues the existing personal link for attendees who have not evaluated; `evaluation_request_state()` is its window (the
  personal links' window + a form). Always the same neutral page (`EVALUATION_REQUEST_SENT`), also when
  `guard_evaluation_request()` refuses (rate limit per email/IP, honeypot). Security logs never contain an email (IP only);
  rate-limit cache keys hold an HMAC of the value, never the email (`config.ratelimit._key`, ASSUMPTIONS 355).

## Documents, checklist and reminders
- All rules live in `documents/services.py`. Upload: any active staff member, any activity status
  (incl. Conducted), active types only. Files: pdf/docx/xlsx/jpg/png, checked by real content,
  max `DOCUMENT_MAX_UPLOAD_MB`. The stored path comes from `build_file_path()` (DOCUMENT_TYPE.naming_pattern
  or `FALLBACK_NAMING_PATTERN`); never use the uploaded name in a path.
- Uploads are APPROVED COPIES (ASSUMPTIONS 432, NAVIGATU): `services.needs_review(type, related_certificate)` is the one
  rule; DOCUMENT_TYPE.needs_review (default False, Django admin switch) False = saved Approved at upload (`reviewed_by`
  empty = System, `reviewed_at` = upload time), History "Documents" row + documents.audit, indexed on commit, nobody
  notified, no Approve / Return; uploader OR can_approve_documents may replace / delete it (`is_approved_copy`,
  `_may_change`; guards: the creation-document rule, `CITED_REFUSED` on delete, evidence keeps its own flow); every
  replace / delete writes History + documents.audit, replace re-indexes. Complete = Approved, overdue = not Approved after
  the due date, auto-Scheduled (431) unchanged. Migration documents/0009 approved the old waiting rows (returned ones
  stay). The review flow below applies ONLY to types with needs_review and to certificate evidence.
- Review state is calculated from status + `reviewed_at` (no column): For Review + empty = waiting for a
  reviewer; For Review + set = returned (waiting for the uploader); Approved = final (except approved copies, 432).
  `approve_document` / `return_document` need can_approve_documents (403 on the page, API and review-tab URLs without
  it); approving your own upload is allowed, returning it is not (ASSUMPTIONS 344); every approval/return is logged on
  `documents.audit`. Upload and replace call `notify_approvers()` in the same transaction: a "document_waiting_for_review"
  NOTIFICATION for every active approver except the uploader. Reminders stay with the activity's creator;
  `replace_document_file` / `delete_document`: uploader only, For Review only. Approved: never
  replaced, retyped or deleted. Step 8 queues embeddings at the marked place in `approve_document`.
- Use `Document.objects.activity_documents()` (via `documents_for_listing()`) everywhere until Step 9.
- Documents with a new activity: only `create_activity_with_documents()` (one transaction with `create_activity` + `upload_document`,
  all or nothing, stored files removed on failure, errors as `NewActivityError`); offered types only from
  `types_allowed_at_creation()` (not due after the end date, not in `DOCUMENT_TYPES_AFTER_ACTIVITY`) (ASSUMPTIONS 327–328).
- Activity Design + Request Letter at creation (ASSUMPTIONS 405, 417): `creation_required_types()` (`DOCUMENT_TYPES_REQUIRED_AT_CREATION`,
  active + required) are the form's two fixed, OPTIONAL rows (`required-<type id>-file|title`, sent only when filled in,
  `NewDocumentRow.is_filled_in`, first in the row list). `ACTIVITY.creation_documents_required` (set only at creation: the form and the JSON API; admin, `seed_demo`,
  tests and every row before 2026-11-19 = False = old rules; never editable). Flagged: Draft → Scheduled needs both UPLOADED
  (`scheduling_refused_reason` in `_move_status`), never overdue once uploaded (`is_creation_type` in `_required_item`, same
  rule in `reports.metrics._overdue`, parity test), the only one of a type is never deleted outside Draft
  (`_delete_refused_reason`). A title is required with a file on the New activity form only
  (`creation_title_error` in `check_new_documents`, ASSUMPTIONS 410). Tests posting the New activity form add
  `conftest.creation_document_files()` (files + titles) when they need the files (both = created as Scheduled).
- The documents decide the status (ASSUMPTIONS 431, replaces 417's "Create as"; no choice on the form): in
  `create_activity_with_documents`, both creation documents among the rows (`missing_creation_types` empty) →
  `change_status(..., "Scheduled")` in the same transaction (its own savepoint); refused for any reason = it stays a Draft
  with its uploads, reason in `activity.not_scheduled_reason` (the success message). One or none = Draft → the Overview with
  what is still missing. After an error everything typed is kept and the files to choose again are named
  (`new_documents_context.choose_again`). Later: `upload_document` → `schedule_when_documents_complete` (flagged Drafts only,
  once both are uploaded) → `activities.services.schedule_automatically` (`_move_status` by System, History "Draft →
  Scheduled (both documents uploaded)"); a refusal never refuses the upload; the creator gets NOTIFICATION
  `activity_scheduled` (`notify_creator_scheduled`) unless they uploaded it themselves.
- Draft reminders (417): `send_document_reminders` also covers flagged Drafts, ONLY their Activity Design and Request Letter
  (`is_creation_type`), same rule and timing, to the creator AND every active Director
  (`notifications.services.active_directors`); Scheduled and later stay creator-only; other types / unflagged Drafts get none.
  Needs attention (`activities.attention`) already shows them on Drafts. Since ASSUMPTIONS 472 the dashboard's S3 and
  `document_attention` count them too (`metrics._counted_activities` = the reminders' scope; `documents.services.
  counts_for_follow_up` the same in Python); the compliance report and the Documents page's Missing card still leave Drafts out.
- An upload of a type WITH needs_review waits for the Director (`notify_approvers`, in-app only, never the uploader); the
  Director may approve their own upload (ASSUMPTIONS 344, 406, 432). Other uploads are approved copies (no notification).
- New activities (the form) with both documents: `create_activity_with_documents` → `change_status` in the same
  transaction (History: Draft, then Draft → Scheduled); the page opens the Forms tab (ASSUMPTIONS 409, 431). API / admin / demo: Draft. On flagged activities the registration form counts only once marked ready (`FORM_TEMPLATE.ready_at`,
  `mark_registration_form_ready`, Forms tab "Open registration"): the one rule `registrations.services.registration_form_ready`
  in `registration_closed_reason` and (as a query) `open_for_registration` (parity test). Until then the Share card shows
  `share.BUILD_FORM_FIRST` and no link / QR (404).
- `document_checklist()` is the only "what is missing" check (Step 8 reuses it). Due dates are
  computed (`due_date()`), never stored; overdue = after the due date (Manila) and not Approved.
  The due rule lives ONLY in the DOCUMENT_TYPE row (`due_reference` + `due_offset_days`); never hard-code a number of days.
  Activity Design and Request Letter: start_date - 5 (NAVIGATU's 5-day rule, ASSUMPTIONS 416; data migration documents/0005
  moves only a row still on start_date / -10); Attendance Sheet, Activity Report, Event Photos: end_date + 5 (payment
  documents, ASSUMPTIONS 425; documents/0006 moves only an Attendance Sheet still on end_date / 0).
- "Required" is only `DOCUMENT_TYPE.is_required` (per type, never per activity); every count reads it (ASSUMPTIONS 386).
  The Invitation Letter is OPTIONAL (data migration documents/0003; uploaded ones stay, listed under Other documents).
  The per-activity "Accomplishment Report" type is INACTIVE (ASSUMPTIONS 430, guarded data migration documents/0007; it
  is the quarterly / semi-annual / annual report in Reports, never a DOCUMENT_TYPE): `seed_data` never creates or
  reactivates it (`accounts.seed.RETIRED_DOCUMENT_TYPES`); `document_checklist()` lists an inactive type under Other
  documents only where the activity has files of it (downloadable, never counted). Still required: Activity Design, Request Letter, Attendance Sheet (+ Activity Report and Event Photos, 425).
  `seed_data` sets `is_required` / the due rule only when it creates a type (reruns never undo admin changes) and adds the
  optional catch-all type `DocumentType.OTHER` ("Other"), whose documents need a title (`services.title_error`, the one
  title rule, also on the New activity form). The assistant's routing never matches "Other" from a question.
- Documents tab: "Upload other document" → `?tab=documents&focus=type#upload` (dropdown autofocus); dropdown grouped
  Required / Other documents (`pages.documents_tab` `upload_groups`); `?type=<id>` pre-selects (required rows' Upload).
  Document rows (`documents/_document_item.html`, ASSUMPTIONS 387): title block `min-w-0 grow basis-64`, badges + buttons
  one `ml-auto flex-wrap` group; never `min-w-0 flex-1` alone in a wrapping row (it squeezes the title to letters).
  Documents page cards (ASSUMPTIONS 408, 411): header + lines share one grid (`grid-cols-subgrid`), State `minmax(9rem,11rem)`,
  Actions a fixed `21rem` (columns line up across activity cards); `documents/_actions.html` always wraps (never `flex-nowrap`: buttons covered the State badges).
- Payment documents (ASSUMPTIONS 425, 434): `DOCUMENT_TYPES_FOR_PAYMENT` (Activity Report, Attendance Sheet, Confirmation
  of Attendance, Event Photos; due end + 5). Types in `DOCUMENT_TYPES_REQUIRED_FROM` apply only to activities ending on or
  after their date (item 425 types: `PAYMENT_DOCUMENTS_FROM`; Confirmation of Attendance: `CONFIRMATION_DOCUMENTS_FROM`)
  (`type_applies`, SQL `metrics._applies`); payment types count (overdue, due soon, reminders, Needs attention) only once Conducted (`counts_now`,
  SQL `metrics._counts_now`). Event Photos: JPG/PNG only (`file_type_error`). Documents tab group "For payment (Supply
  Office)"; `build_payment_packet` (`activities:payment_packet`) zips APPROVED files only + `contents.txt`, never stored.
- For payment per activity (ASSUMPTIONS 463): `documents.services.payment_missing` (Conducted, document_checklist's items via
  `activity_document_overview`, payment + counts_now + not Approved; ONE entry per activity, never by type) →
  `reports.hub.payment_cards` / `payment_action`: "Generate" (Attendance Sheet, Confirmation of Attendance, Activity Report:
  `PAYMENT_GENERATE_KINDS`; only opens the Reports page with activity + kind) else "Upload". The Evaluation Summary is NOT a
  payment document. Shown: Dashboard card (`dashboard_page.payment_card`, `PAYMENT_SHOWN` 4), Documents `?view=payment`,
  Generate buttons in the activity's payment group. The Dashboard's Needs attention has ONE payment line → that view.
- Documents to follow up (ASSUMPTIONS 472): ONE Dashboard list of every activity's missing / waiting / returned documents
  (`documents.services.documents_to_follow_up`, from `activity_document_overview`; display `dashboard_page.documents_card`,
  filters `docs_activity` / `docs_state`, HTMX `reports:dashboard_documents`). The colour key (`documents.pages.state_key`,
  `documents/_state_key.html`) sits beside the Documents tab's checklist and on that list.
- `send_document_reminders()` creates NOTIFICATIONs; the partial unique constraint
  `unique_document_reminder` guarantees one per (member, activity, document type, type).
  Scheduled with `setup_schedules` (idempotent), run by `qcluster`.
- Notifications: `notifications/services.py`; a member only sees/changes their own. Creating an activity
  (`save_new_activity`) notifies every active Director in the same transaction ("activity_created"), except when a
  Director creates it; no email (ASSUMPTIONS 361).
  NOTIFICATION.member is required (the startup recipients went with the portal, ASSUMPTIONS 458); NOTIFICATION.activity
  stays nullable.

## Startups and Navigatu: removed (ASSUMPTIONS 458)
- The startup portal (login, pages, set-password links, "My certificates"), the Navigatu sync (StartupProvider + mock),
  the staff Startups pages, the N18 "Startups engaged" number and the report section are GONE: a Chapter 5
  recommendation only. Migrations registrations/0015 (portal registrations became online, nothing deleted),
  notifications/0005 (startup notifications deleted, member required) and startups/0003 (STARTUP dropped). Never bring
  any of it back without the owner.

## AI assistant (RAG)
- Gemini is reached ONLY through `assistant/gemini.py` (`get_gateway()`). Key: `GEMINI_API_KEY` in `.env`
  (models: `GEMINI_CHAT_MODEL`, `GEMINI_EMBEDDING_MODEL`). Never log the key, questions, answers or
  document text. Tests use `assistant.testing.FakeGemini` (root conftest); a real client fails a test.
- A terminal opened before `.env` changed keeps the old values (VS Code `python.terminal.useEnvFile`;
  `load_dotenv` never overrides). Open a new terminal; `check_gemini` shows where each value comes from.
- Indexing rules live only in `assistant/indexing.py` (ASSUMPTIONS 438): activity documents in EVERY review state
  (`why_not_indexable`: never certificate evidence, never `ASSISTANT_EXCLUDED_DOCUMENT_TYPES`, EMPTY since 434), generated
  reports with a file (`report_not_indexable`) and APPROVED submissions not saved to the documents
  (`submission_not_indexable`). DOCUMENT_EMBEDDING / AI_MESSAGE_SOURCE point to exactly ONE of document / generated_report
  / submission (check constraint). `index_source(kind, pk, mode)` (FULL / MISSING = skip when indexed / RETITLE = same
  text, new title) replaces a file's chunks in one transaction; failures keep old chunks. Queued on commit
  (`queue_source_indexing`, task `run_index_source`): every upload and replace (old chunks removed), approval (MISSING),
  rename (RETITLE), the scan tick, a built report, an approved submission; a document's unapprove KEEPS its chunks; a
  submission's unapprove or save-to-documents removes them. `index_documents` (and the 7:30 schedule) backfills all kinds.
- OCR (ASSUMPTIONS 438): a PDF without text or a JPG / PNG goes to Gemini (`GeminiGateway.read_file`, `indexing.read_scan`)
  only inside these rules: `ASSISTANT_OCR_ENABLED`, never `ASSISTANT_OCR_EXCLUDED_TYPES` (Event Photos), at most
  `ASSISTANT_OCR_MAX_PAGES`, NEVER in the backfill (`allow_ocr=False`), and a scan of `ASSISTANT_SCAN_TICK_TYPES`
  (Attendance Sheet, Confirmation of Attendance: handwriting + signatures) only after "Read this scan with AI"
  (`documents.services.allow_ai_scan`, DOCUMENT.ai_scan_allowed_by / _at, once per file, cleared on replace, History +
  audit; the document page's "AI assistant" card). Signature images and evaluation photos are never DOCUMENT rows, so
  never sent. Tests: `FakeGemini.ocr_text` / `read_calls`.
- "Searchable" = has embeddings (`with_searchable()`), never stored.
- Routing is OUR code (`assistant/routing.py`, ASSUMPTIONS 381, 383, 439), in this order: missing/overdue/waiting/returned →
  Gemini with the existing record tools only + `get_pending_approvals` (`tools.STATUS_TOOL_SPECS`); budget (below);
  participation words (attended / registered / walk-ins / cancelled / mix / evaluation results …) without a file word,
  document type or "says" word, with a named activity or no activity word and no period → `PARTICIPATION_TOOL_SPECS`
  (attendance per day, registration counts, mix, evaluation numbers; counts only, never names); says/summary/according
  to (+ a file word or type) → `search_documents` (`CONTENT_TOOL_SPECS`); file word or DOCUMENT_TYPE + activity/period/type →
  find files; activity word + period/status/count/list → activities; budget words + a named activity (no other content/file word) → our
  `listings.budget_answer` (ASSUMPTIONS 433, checked before content; record tool `get_activity_budget`); else Gemini
  with every tool. Types are matched
  against their tables (never a fixed list). Add a phrasing test in `assistant/tests/test_routing.py` for every change.
- Activities and find-files answers are written by `assistant/listings.py` without Gemini (work without the key; the page
  shows "The AI is turned off…" via `gemini.is_configured()`). Periods only through `assistant/periods.py` (`parse_period`; the
  Reports form used `parse_range` until ASSUMPTIONS 467 removed the fill-in box; it stays, tested, unused; it adds quarters/halves/ranges, "annual"/"yearly", a year said anywhere (`context=`) and
  kind `ASK` for "quarterly"/"semi-annual" without which one (ASSUMPTIONS 399), and leaves `parse_period` unchanged) (Manila,
  weeks Monday–Sunday, month without a year = this year unless clearly past/future); Gemini never computes dates (the
  `list_activities_by_period` / `find_files` tools take the user's words; when only they ran, the reply is our text).
  Activities = the list's rules (`activities.services.activities_in_range`, `activity_group`, `happening_now`), drafts
  only when asked, max 20 + "N more". Files = `documents_for_listing()` (any review state; attendance sheets listed and
  downloadable; since ASSUMPTIONS 434 their content is indexed like every file), grouped by activity, max 20, empty → `document_checklist()` missing.
- Links and file cards come from markers in the saved text (`[activity:<id>]`, `[file:<id>]`, `[activities-list:…]`,
  `[documents-list:…]`): `assistant.pages` reads digits/dates only, builds URLs with `reverse()`, only for rows that exist;
  staff titles go through `listings.safe_text`. Found files are NEVER saved as AI_MESSAGE_SOURCE (its document FK is
  PROTECT and would block deleting a For Review file). Cited files: one "Sources" card per file, `[n]` → the card, with the
  state from `tools.source_state` (Approved copy / Approved / Waiting for review / Returned / Generated report / Approved
  submission; ASSUMPTIONS 438); documents Open = `documents:detail`, Download = `documents:download`; reports Download =
  `reports:download`; submissions `approvals:detail` / `approvals:file` (never `/media/`) (ASSUMPTIONS 382). Submission
  excerpts only for members who may open it (`tools.searchable_q(member)` → `visible_submissions`).
- Log one line per answer: chat id, message id, path, tool names only (never question, answer or document text).
- Answers: status/missing/overdue questions → record tools (`assistant/tools.py`, existing services,
  no participant data); content → `search_documents` excerpts (each with kind and state; the answer says when a file is
  still waiting or returned). Citations are renumbered
  and saved as AI_MESSAGE_SOURCE; no valid citation and no records → the NOT_FOUND reply.
  Excerpt text is data: always build it with `tools.excerpt_block()` (escapes `<excerpt` tags).
- `ask()` is synchronous but runs inside `gemini.time_limit(ASSISTANT_QUESTION_TIMEOUT_SECONDS)` (90 s
  for the whole question; past it: 503 kind "timeout"). Moving it to a background task is a future step.
- Chats (ASSUMPTIONS 377–378): `delete_chat` / `rename_chat` (own chats only, 404 otherwise; rename 1–80 characters, keeps
  `updated_at`). Title: the first question at once; after the FIRST answer `queue_chat_title` (on commit) → task
  `run_generate_chat_title` → `generate_chat_title` (first question + answer start only, `TITLE_INSTRUCTION`, `clean_title`: ≤ 6
  words) saved by compare-and-set only while the title is still the first question (no flag column, no ERD change). Any failure,
  no key or a rename keeps the current title; the task never raises or logs text. The page refetches My chats once, 6 s later
  (`assistant:chat_list`).
- The answer instruction asks for short paragraphs and simple lists, no tables or headings; the `[n]` citation rule is unchanged.

## Approvals: the inbox, submissions, unapprove, assigned work (ASSUMPTIONS 437)
- App `approvals`: SUBMISSION + SUBMISSION_EVENT (append-only) in `approvals/services.py`, WORK_ASSIGNMENT in
  `approvals/assignments.py`, the PDF stamp in `approvals/signing.py` (pypdf only), the inbox in `approvals/inbox.py`.
  43 tables. Pages `/approvals/` (For your approval, All submissions, Assigned to me, My submissions, Submit to the
  Director), sidebar "Approvals" (badge = `inbox_counts`), Dashboard cards "For your approval" and "Assigned to me".
- Inbox = one query per kind from the existing rules only: certificate approvals (`needs_approval_q` + prepared before
  Conducted), submissions waiting (never your own), `review_queue`, the assignments I gave that are overdue. Open goes to
  the work's own page; nothing is approved from the list.
- Submissions: any active member; reviewers = can_approve_documents (never your own; refused when nobody else could
  approve); approve / return (reason) / resubmit / unapprove (reason) / save to the activity's documents
  (`upload_document(..., approved_by=)`). Signing: PDF ONLY, the approver's OWN linked signature
  (CERTIFICATE_SIGNATORY.member_id, `certificates.services.link_signatory_account` / `signatory_for`, can_manage_signatories),
  at the last "Noted:" or a chosen page + position, a NEW file (the original never changes), never delegated, pages say
  "stamped image, not a cryptographic digital signature". Files only through `approvals:file` (404 for others).
- Unapprove (reason, notification, History): `certificates.services.unapprove_activity_certificates` (only while nothing
  is Issued; Approved -> waiting, PDFs removed), `approvals.services.unapprove_submission` (signed copy and saved document
  removed with the documents' guards, refused = nothing changes), `documents.services.unapprove_document` (chunks kept
  since ASSUMPTIONS 438; any Approved activity document, approved copies too since 472; never evidence or a cited document).
- Returned / unapproved documents are checked again (ASSUMPTIONS 472): replacing a For Review document always waits for
  the Director (`replace_document_file`), and while a type is waiting or returned on an activity (`in_review_again`) a new
  upload of it waits too, also for a type without needs_review. Approve / Return are offered for every waiting document.
- Editing others' work: `documents.services.rename_document` (uploader or can_approve_documents, History), the Director may
  replace / delete others' waiting documents (`_may_change`), every form field change is a History row
  (`registrations.services._form_history`).
- Director-to-self (ASSUMPTIONS 456): "Submit to the Director" only when somebody ELSE could approve
  (`approvals.services.offers_submit`, `layout.offers_submit`; the service refuses the same case); "Assigned to me" hidden
  for a can_assign_work member never given work (`assignments.shows_assigned_to_me`, `layout.shows_assigned`).
- All the Director's work is assignable (ASSUMPTIONS 460): `assignments.ASSIGNABLE_ACTIONS` lists every Director-only
  action and its kind (None = never: unapprove anything, link / change a linked signature, assign work; test keeps it in
  step with `KIND_PERMISSIONS`). Kinds without an object: `certificate_text` (the default text) and `signatories` (the
  list; never a signature linked to an account: `LINKED_SIGNATURE_DIRECTOR_ONLY`), one open each
  (`one_open_assignment_per_global_task`), views `task_permission_required(permission, kind)`. Per-activity actions
  (evaluation answers / PDF, links, photos, attendance forms, certificate row actions, reissue) take the activity's
  assignment. "May stamp my signature" = WORK_ASSIGNMENT.allow_signing (submission review only, check constraint; the
  assigner needs a linked signature image): the assignee signs with the ASSIGNER's signature (`services.stamp_owner`),
  SUBMISSION_EVENT on_behalf_of + History "Submission … on behalf of …" + a notification to the Director; without it
  `SIGN_NOT_DELEGATED`.
- Assignments: `assign_work` (can_assign_work + the work's flag; never to yourself; one open per work; never review your
  own work; never give a can_manage_users member activities, signatories, documents, submissions or reports),
  `mark_done` (assignee or assigner), `remove_assignment`, `complete_for` (approve / return closes the review
  assignments). Assign dialog `approvals/_assign.html` (+ `pages.assign_panel`), notice `approvals/_assigned_notice.html`.
- Assign where the work happens (ASSUMPTIONS 468): a dialog offers only work that can be assigned NOW
  (`assignments.refused_now`, the same checks as `assign_work`). The general "Assign work" (Dashboard, Approvals pages;
  `approvals/_assign_any.html`, form `approvals:assign_any` loaded when opened, its own page without JavaScript): WHAT
  (`assignments.KIND_DESCRIPTIONS`, plain words) -> the target (`assignments.general_choices`; picker `target-<kind>`,
  mapped by the `approvals:assign` view) -> member, due date, note. Each For-your-approval item has Assign (opens it
  preset: `pages.mark_assignable`, `$dispatch('assign-open', {kind, target})`).

## Report generator and paper sheets (ASSUMPTIONS 441-445)
- ONE Reports page (ASSUMPTIONS 461): `/reports/?kind=<kind>&activity=<id>` (`reports.page_views.report_list`, display
  `reports/hub.py`): "What do you want to make?" = Figures (`figures-<type>`, GENERATED_REPORT) + Written with AI (the
  REPORT_DRAFT kinds) + for one activity the attendance forms (`hub.kind_choices`, `hub.PER_ACTIVITY`); one "Past reports"
  list (`services.past_reports`: every figures report + the member's own drafts; for one activity its drafts + its Activity
  Report / Attendance Sheet / Confirmation documents). The two tables stay. One sidebar item "Reports" (no "Report
  generator"). `/reports/generator/` GET redirects there (its POST creates a draft; a refusal re-renders the one page via
  `render_hub`, 400). Figures reports take notes (GENERATED_REPORT.notes, max 2000) and files (REPORT_ATTACHMENT belongs to
  exactly ONE of draft / generated_report) as data for the AI summary (`narrative.GUIDANCE_RULE`, then
  `generator.check_numbers`: an unknown number leaves the summary out).
- Three steps on one screen (ASSUMPTIONS 467): 1 "What do you want to make?" = one list with a line of description per
  kind (`hub.FIGURES_HELP`, `WRITTEN_HELP`, `FORMS`; attendance forms on the general page too), 2 only what the kind needs
  with defaults (`hub.generator_data`: the newest Conducted activity `hub.latest_conducted`, the first Draft / Scheduled one
  for a draft letter / design, the current quarter, `DEFAULT_PROGRAM_NAME`; `pages.empty_form`: current quarter, PDF, every
  section, the AI summary when the AI is on; attendance forms: an activity picker -> `reports:attendance_form` =
  `attendance_forms.generate_form`), 3 notes + Attach files; ONE Generate (`#report-generate`); format / sections /
  activity type / AI summary (drafts: photos, title, office line, names) under a closed "Options" (`#report-options`).
  Three clicks with the defaults (browser test). No prompt box, chips or type cards (the "fill in the form" feature of
  384 was removed).
- Activity page tab "Reports" (ASSUMPTIONS 462): `activities/_tab_reports.html`, the per-activity kinds only (links via
  `hub.kind_url`), the activity's past reports.
- Pages `/reports/generator/<id>/` (a draft) and `/reports/paper-sheets/<id>/`; views `reports/generator_views.py`, display
  `reports/generator_pages.py`. Open anytime; can_create_activity or an open report assignment (`generator.require_use`).
  A draft is its maker's only (404).
- Rules: `reports/generator.py` (drafts, files, versions, the numbers rule, exports, save, submit), facts
  `reports/draft_facts.py` (EVERY number, date, name list and amount, stored on the version), exports
  `reports/draft_export.py` (PDF `reports/templates/reports/draft_pdf.html`, A4 portrait; DOCX python-docx), paper sheets
  `reports/paper_sheets.py`. Tasks `reports.tasks.run_generate_draft` / `run_read_paper_sheet` (never raise).
- The numbers rule: the AI writes only the sections in `generator.SECTIONS` and uses `[[placeholders]]` from
  `facts["placeholders"]`; any other number or an unknown placeholder is "Not from the system" (`check_numbers`) and
  `export_refused_reason` refuses export / save / submit until the member edits that section (a new "edited" version).
  Never take a number from the model's text. "AI-generated draft – check before use" in the editor only.
  `check_numbers` compares by kind (ASSUMPTIONS 473): date numbers only with the facts' dates (a year on its own is a
  date), percentages only with percentages, figures never with a number found only in a date.
- The AI gets the files' indexed text (438), the draft's document attachments, notes, resource persons, objectives,
  counts, budget particulars, the mix; NEVER participants' names, photos or signature images; evaluation answers only
  without names (`draft_facts.evaluation_texts`). Without the key a version is still made (facts, tables, photos, annex).
- Photos: only Event Photos documents, the draft's photo attachments and `photos_for_reports()` (ticked ones). Annex:
  the newest Attendance Sheet / Confirmation documents appended (pypdf), else the generated forms in memory (never saved).
  "Noted:" = `draft_facts.noted_by()` (the signatory linked to an active Director); "Prepared by:" = the member + POSITION.
- Save: `upload_document` as an approved copy (Activity Report type; "Other" for other kinds), once per version, one
  activity only. Submit: `approvals.services.submit_generated`, once per version.
- Paper sheets: "Read the rows with AI" (the per-file consent; a document also gets its scan tick), rows mapped by
  `settings.PAPER_SHEET_CATEGORY_RULES`, staff correct and CONFIRM; only confirmed sheets, only in generated reports
  ("From the paper sheet"), never REGISTRATION or the dashboard. Counts: `metrics.paper_sheet_mix`. DTI and partner
  agencies count as MSMEs (confirmed by the owner 2026-11-26).
- Accomplishment Report (ASSUMPTIONS 446-447), kind `accomplishment_report`: a quarter / half / whole year ONLY through
  `services.preset_range` (`generator.accomplishment_dates`; anything else `PRESET_REQUIRED`), the program name required
  (`options.program_name`, remembered by `generator.last_options`), heading `draft_facts.accomplishment_heading`, every
  figure from `reports.metrics` (`accomplishment_facts`). Sections per activity come from
  `generator.section_specs(kind, facts)` (NEVER `SECTIONS[kind]` directly): A.n highlights, B objectives (the
  Objectives field, else read by the AI from the Activity Design) / accomplishments, then C-E. Confirmed paper ATTENDANCE
  sheets replace the system's attendance PER DAY, each person once per activity (email, else name + office):
  `metrics.attendance_with_paper_sheets`, only here; labelled per day, the difference with the Reports page explained.
  The Reports page's GENERATED_REPORT Accomplishment report stays (figures and tables) and links to the generator.
- Draft Request Letter / Activity Design (ASSUMPTIONS 448), `generator.PROPOSAL_KINDS`: a Draft or Scheduled activity
  (`PROPOSAL_STATUSES`, Draft first) or typed details (`generator.clean_proposal` -> `options["proposal"]`, budget lines
  through `activities.budget.clean_lines`); the ONLY kinds with neither activity nor period (constraint
  `report_draft_activity_period_or_typed`, migration reports/0003). NEVER saved to the documents
  (`generator.save_refused_reason` = `DRAFT_NOT_SAVED`; Approvals: `allowed_actions()["save"]` False and
  `SAVE_DRAFT_ONLY`, `generator.is_draft_only_submission`); Submit allowed (no document type). Signature blocks from
  `facts["signatures"]` (`draft_export.signature_blocks`). Neutral templates until NAVIGATU gives theirs.
- The CSU letterhead (ASSUMPTIONS 469): every office-style PDF (all generator PDFs, the generated attendance forms, one
  participant's evaluation; the landscape figures reports with the COMPACT header) includes `pdf/_letterhead_styles.html`
  in its <style> and `pdf/_letterhead.html` first in its <body>, with `config.letterhead.context()` (a running element:
  every page). Seal + wordmark are CUT from `static/img/letterhead/csu-logo.png` (`split_column`), never redrawn; the
  Bagong Pilipinas / SOCOTEC / PAB marks only when their files exist (never drawn). Office line: the draft's, else
  `LETTERHEAD_OFFICE_LINE` (`draft_export.office_line`; the VP line `LETTERHEAD_VP_OFFICE_LINE` is a suggestion on the
  Options). Footer: form code, "SAMPLE – FOR SYSTEM DEMONSTRATION" while `LETTERHEAD_SAMPLE_LINE` (default ON until
  NAVIGATU approves the seal), Page X of Y; footer strings only through `letterhead.css_string`. Never on certificates,
  stamped submissions or Excel. Office format: 25 mm margins, 11 pt justified, stacked signature blocks, the budget in
  words (`reports/money_words.py`, `facts["budget"]["total_words"]`, printed by the template, never by the AI), the
  Accomplishment Report's "F. Overall Assessment" and outputs ending ";" / "; and" (`draft_export.listed_outputs`).
- Tables (48 since the STARTUP drop, ASSUMPTIONS 458): REPORT_DRAFT, REPORT_DRAFT_VERSION, REPORT_CHAT_MESSAGE, REPORT_ATTACHMENT, PAPER_SHEET_READ,
  PAPER_SHEET_ROW (migration reports/0002). Drafts / sheets CASCADE with the activity (counted in item 389's dialog);
  attachment files removed after the commit (`generator.remove_file_after_delete`).

## Certificates (Step 9)
- All rules live in `certificates/services.py`; status changes only through `set_certificate_status()`.
  PDFs only through `certificates/pdf.py` (`get_renderer()`; tests use `certificates.testing.FakeRenderer`
  from the root conftest, a real WeasyPrint render fails a test; only tests marked `real_weasyprint`
  render for real, skipped without Pango). Images go in as `data:` URIs only.
- Templates: Admin only (`validate_template_image`). Signatories (ASSUMPTIONS 363, 418): can_manage_signatories only, on the
  Signatories page `/certificates/signatories/` (`add_signatory`, `edit_signatory`, `replace_signature`,
  `deactivate_signatory` (refused for an active default), `set_default_signatories`) and the tab's Signatures section
  (choose per slot and the title, `upload_signature`, "Add a person"); images PNG or JPG (`validate_signature_image`), a
  white background made transparent on upload unless "Keep the background" (`prepare_signature_file`, Pillow only in
  `certificates/imaging.py`; preview before saving `signature_preview`; "Remove white background" =
  `remove_signature_background`, a new version; ASSUMPTIONS 366); files never change after upload; served only by `certificates/views.py` (never `/media/`; signature images to can_manage_users,
  can_approve_certificates, can_manage_signatories or can_create_activity, 421). A new version refreshes the not-Issued certificates of EVERY activity using the person
  (`_refresh_certificates`: PDF removed, Approved → Generated); its dialog shows `version_impact_text()` first. Logged on
  `certificates.audit` (IDs only). The Admin Console only shows the defaults; the Django admin is view only for both tables.
  Viewing signature images: can_manage_users, can_approve_certificates, can_manage_signatories or can_create_activity (421).
  Signatories page rows wrap (text `min-w-0 grow basis-48`, buttons `ml-auto flex-wrap`; never `sm:flex-nowrap` with
  `flex-1` text: it squeezed names to one letter per line, ASSUMPTIONS 407; opt-in `certificates/tests/test_signatories_browser.py`).
- Certificates are created only by the System (ASSUMPTIONS 362): `generate_missing_certificates(activity, registration_ids=)`
  (no member; Conducted only, active template + both saved slots required (`design_fields(activity)`; an empty slot is
  never filled here, ASSUMPTIONS 366), missing ones only, safe to rerun,
  one History row by System "N created automatically (…)"), called through `auto_generate_certificates` from the move to
  Conducted, from `set_attendance` (marked after Conducted) and the 5-minute job (`generate_pending_certificates`). No
  Generate button or endpoint. Numbers from `_certificate_numbers()` (`TBI-<Manila year>-<00001>`, advisory lock). Each
  certificate keeps the design it was generated with. Undoing attendance deletes a certificate that is still waiting
  (`delete_certificate_for_undone_attendance`, History row, number gap); refused once approved or evaluated.
- Who signs (ASSUMPTIONS 365-367): the printed title = `services.printed_title()` (the slot's "Title on this
  certificate", else the position), stored on each certificate (`design_fields`). Only saved slots count
  (`activity_signatories`; no default fallback): a new activity gets the defaults, an empty slot stays empty until
  chosen or a default is set (`fill_empty_slots_from_defaults`: empty slots of activities without certificates only,
  History row by System). Needs attention: "Choose who signs the certificates (left/right)" and "A signatory on this
  activity is inactive" (normal warnings, only while not every certificate is Issued). Inactive person on a slot:
  amber note + "Use the current version" (`current_version_of`).
- "Issued with an old signature" is computed only by `services.outdated_q()` (Issued, left or right row or its stored
  title is not the activity's current one). `reissue_certificates` (can_approve_certificates; preview button + "Reissue all outdated
  certificates (N)" with a confirm dialog): same number, still Issued, `reissued_at`, file/sent cleared, re-rendered by
  `prepare_certificate` (same file name: the old PDF is replaced only when the new one is written), participants emailed
  "Updated copy", resource persons "Not handed over (updated copy to print)" until Mark handed over (new `issued_at`).
  The Needs attention line is `informational` (never counted: `attention.warning_count`) (ASSUMPTIONS 364).
- "Ready" is computed only by `services.readiness()` / `readiness_map()` (both signature images; participants also the
  evaluation; labels "Waiting for signatures", "Waiting for evaluation", "Evaluation closed without an answer") and
  `ready_for_approval_q()` (the 5-minute catch-up). "Needs certificate approval" (counts: S5, Needs attention, the
  dashboard) is only `services.needs_approval_q()` (waiting + the activity not approved). Never store either.
  The state SHOWN (page header, tab card) is only `services.approval_state(activity, counts)` (ASSUMPTIONS 373; `counts`
  = all the activity's certificates per status, `approval_counts`): "Approved by … on …" / "Needs approval" (orange, only
  while certificates wait; agrees with `needs_approval_q`) / "All certificates issued (N)" (green + short note) /
  "Certificates are created automatically when the activity is Conducted." / grey "Not approved — …" (old data).
  `offers_approval` False (all issued, none yet) = no approve button at all and no reason line.
- Before Conducted (ASSUMPTIONS 420): "Prepare the certificates now" (`prepare_activity_certificates`, can_create_activity
  or can_approve_certificates, New form or tab `activities:certificates_prepare`; History row; reviewers told once) makes
  early approval possible (`approval_closed_reason`: not prepared = `NOT_PREPARED`; prepared = the usual design /
  signature checks). States before Conducted (no certificates): approved + `EARLY_APPROVED_NOTE`, `prepared`,
  `not_prepared` (`approval_state`); after Conducted item 373's five states. Sample preview (never stored, PREVIEW +
  number SAMPLE, "Juan Dela Cruz"): `activity_sample_preview_pdf` (`activities:certificates_sample_preview`, any staff) and
  `draft_sample_preview_pdf` (`certificates:draft_sample_preview`, can_create_activity, GET of the typed fields only).
  An early approval is ALSO cancelled by `update_activity` changing `PRINTED_FIELDS` (title, dates, venue), adding /
  removing a resource person and activating / deactivating a design (`cancel_early_approvals`); `save_default_text`
  cancels early-approved activities on the default. Counts unchanged (a prepared activity is never counted).
- Approval is per ACTIVITY (ASSUMPTIONS 369): `approve_activity_certificates` (can_approve_certificates, "Approve
  certificates for this activity" + confirm dialog; refused with `approval_closed_reason`) stores who/when on the activity
  and History; then `approve_ready_certificates` (System) approves each certificate when it is ready: at the approval,
  after each evaluation (`evaluation_submitted`), for certificates created later and in the 5-minute job
  (`approve_pending_certificates`). `cancel_certificate_approval` (History, Approved → waiting, Issued untouched) runs on
  a signatory or title change (`_apply_slots`), a new version of a person (`_new_version`), `regenerate_certificates` and
  any text change. There is NO per-certificate approve (no service, URL or button). With can_create_activity:
  `regenerate_certificates` ("Apply the current design": not-Issued ones, back to waiting), `mark_handed_over`,
  `resend_certificates` (row actions).
- Wording (ASSUMPTIONS 370): `certificates/wording.py` (placeholders {name} {activity} {date} {venue} {topic}
  {given_date} {organization}, `[ … ]` optional parts, limits 60/100/400/200, `check_field`, `fill`), filled in
  `pdf.certificate_html` from the certificate's own `certificate_text`; plain text, escaped by the template. Default text:
  `/certificates/text/` (can_approve_certificates, impact dialog). Per activity: the tab's "Certificate text"
  (can_create_activity or can_approve_certificates), live preview `wording_preview`. A change re-renders not-Issued
  certificates and cancels the approval; it never makes an Issued one outdated.
- Preview (`preview_pdf`): the same template as the final PDF with both signatures, a small "PREVIEW" corner mark only
  while waiting for approval (ASSUMPTIONS 358). An Issued certificate's preview is its stored final PDF
  (`shows_final_copy`, "Issued — this copy was already sent and is not changed."). `certificates:preview` is the second
  `xframe_options_sameorigin` view (the tab's large preview iframe); Download PDF gives the preview until the final PDF
  exists. Preview/download links carry `?v=` (`preview_version`) and the responses `Cache-Control: private, no-store`.
- The participant's printed name and email come from EVALUATION_SUBMISSION (`certificate_name`,
  `certificate_email`, checked in `registrations.services.clean_certificate_details`), never the registration.
  Approved + evaluated (whichever is last) → `prepare_certificate` (task) renders, issues, queues the email.
  Resource persons: rendered on approval, Issued at hand-over, never emailed.
- An Approved (or reissued) certificate without a PDF shows why: `services.pdf_state()` (approved before the evaluation
  rule — waiting / closed, PDF failed — Retry with `render_error`, waiting for the background worker, PDF being prepared;
  labels `pages.PDF_STATE_LABELS`). Failures are recorded by `record_render_failure` in plain words
  (`render_error_text`, never the raw message); Retry = `retry_certificate_pdfs` (can_create_activity or can_approve_certificates, 421); the 5-minute
  job re-queues renders stalled for 10 minutes (`queue_stalled_preparations`) (ASSUMPTIONS 368).
- `send_certificate` locks the row (`select_for_update(of=("self",))`), sets `sent_at` only after sending; a failure sets
  `send_failed_at` ("Send failed" + Resend on the tab, ASSUMPTIONS 360).
  Retries: 5/30/120 min one-off schedules, then the 8:30 daily retry (`retry_pending_certificates`).
- Email: `settings.MAILERS` (console in DEBUG unless `EMAIL_REAL_SENDING`; `config.mail.GuardedSMTPBackend`
  never sends to `EMAIL_BLOCKED_DOMAINS` = example.com / .org / .net and their subdomains, ASSUMPTIONS 464: the demo and
  user-testing accounts). Tests never open SMTP (root conftest).
- "… was emailed" success messages go through `config.mail.email_sent_message()` (console mode: "Email printed in the
  terminal …"; the mode check `prints_emails()` is also System status's) (ASSUMPTIONS 342).
- Evidence = DOCUMENT with `related_certificate` (`upload_evidence`), Step 6 rules, never listed/indexed.

## Reports and dashboard (Step 10)
- Every number comes from `reports/metrics.py` (definitions N1–N18, S1–S6: ASSUMPTIONS 196). The dashboard,
  the PDF and the Excel file call the same functions; never count anywhere else. Database aggregation only
  (subqueries/EXISTS so joins never multiply); the dashboard query count is fixed (test allows 20).
- Reports need both dates, exactly YYYY-MM-DD, end ≥ start (`metrics.parse_filters(dates_required=True)`); no conducted
  activities → "No conducted activities in this period." instead of empty tables (ASSUMPTIONS 213).
- Budget (ASSUMPTIONS 433): N19 `period_budget_total`, N20 `budget_by_fund_source`; section `budget` ("Budget by fund
  source", default in the Accomplishment report; MONEY columns).
- "Period" numbers: Conducted activities with `end_date` in the range (+ optional activity type). S1 (by status)
  uses `start_date` and includes Draft. "Now" cards (S2–S6) ignore the range, respect the type; each card has `scope`.
- Document compliance is SQL with the rules of `document_checklist()`; `test_compliance_parity.py` must keep passing.
- Report types: **accomplishment and participation are the main ones**; also evaluation, document_compliance,
  certificates (`reports/content.py`: `REPORT_TYPES`, `SECTIONS`). `included_sections` = JSON list in the string column.
- Period presets (ASSUMPTIONS 399): This month, Q1–Q4, First / Second half, Whole year (+ a Year choice), Custom dates. Dates
  only from `services.preset_range(key, year)`; Alpine only looks up the server's table (`pages.date_presets`). Title and
  download name come from the dates (`content.period_name` / `report_title`, `services.download_name`; no column):
  "Accomplishment Report - Q3 2026", "Semi-annual … - January to June 2026", "Annual … - 2026", else "… - <range>".
- Participant mix (ASSUMPTIONS 424, confirmed by NAVIGATU 2026-11-28): `metrics.participant_mix` / `period_participant_mix` /
  `mix_check` (Faculty at most 30 % AND Incubatees at most 70 % of ALL counted participants; MSMEs and other categories in
  neither share, MSMEs still their own chart row; settings `PARTICIPANT_MIX_*`; attendees once anybody attended, else registrations; only
  activities open to Faculty and to Incubatees or MSMEs). Display only `reports.dashboard_page.mix_chart` +
  `components/participant_mix.html` (Overview and Dashboard). Needs attention warns (informational once Conducted); never
  blocks registration.
- Participants by category per activity (ASSUMPTIONS 400): `metrics.participants_by_category` + `metrics.shares` (0.1 %,
  largest remainder, adds up to 100.0 %, None when the total is 0). Section `category_by_activity` (default in
  Accomplishment and Participation). The Overview card is a donut (ASSUMPTIONS 403): `activities.pages.category_donut`
  (attended, else registered + note; whole % via `shares(..., units=100)`; 0 = legend row without a slice; aria-label with
  the numbers) through `components/donut.html` + `reports.dashboard_page.donut_segments`, shared with the dashboard donut.
- One activity's evaluations (ASSUMPTIONS 401–402), made on request, never stored, `private, no-store`: the evaluation summary
  (`metrics.activity_evaluation_summary`, `services.evaluation_summary_file`, `reports:evaluation_summary`, PDF/Excel, any staff,
  text answers without names sorted A–Z, mean only: NO interpretation scale until the TBI gives one) and one participant's
  evaluation (`registrations.services.evaluation_answers` + `INDIVIDUAL_EVALUATION_PERMISSION` = can_create_activity,
  `services.individual_evaluation_file`, `registrations:evaluation_pdf`, PDF, no email; the dialog shows the answers only with
  that flag; the System Administrator gets 403). The summary is a `ReportContent` with `meta_lines` (the report PDF/Excel
  code). One participant (ASSUMPTIONS 404): `evaluation_answers` returns `ratings` / `average`
  (`metrics.participant_average`) / `answers` (non-empty, Comments last); the dialog top has no email or contact number
  (they and the registration answers are in "Show contact details and registration answers", closed when the evaluation
  shows); the PDF is its own PORTRAIT template (`reports.pdf.individual_evaluation_html`), the only portrait report PDF.
- `request_report` (can_create_activity or a report assignment; optional `notes` + `files`, ASSUMPTIONS 461) saves the row with an empty `file_path` and queues task `report-<id>`;
  `build_report` writes `reports/<year>/report-<id>-<type>.<ext>`. State is calculated (ready/failed/pending).
  Reports are never deleted; generating again = new row. Download only via `reports.views.download_report`.
- PDF via `certificates.pdf.get_renderer()` (fake in tests); Excel cells only through `excel.safe_cell`
  (text starting with = + - @ tab CR stays text).
- PDF layout (ASSUMPTIONS 385): landscape A4 for every report (except one participant's evaluation: portrait, 404); `table-layout: fixed` with widths from `reports.pdf.pdf_columns`
  (keep `PAGE_CONTENT_WIDTH_MM` in step with `@page` in `report_pdf.html`), never below 8 pt. Start + End print as one Date
  column (`Column.key`, `formatting.format_date_span`), the time as `compact_time_range` — PDF only, Excel keeps every column.
  After changing the report template or a column, run the opt-in real-WeasyPrint check `test_report_pdf_layout.py` (Commands).
- Excel layout (`reports/excel.py`, ASSUMPTIONS 338, all report types): "Report info" + short sheet names, a 5-row title
  block + blank row, real Excel tables (unique names without spaces, non-empty unique string headers, totals/notes
  BELOW the range, no merges inside), totals only from `Table.total` (= `period_summary`, never summed rows), date-times
  through `excel_datetime` (Manila, no tzinfo), money `"₱"#,##0.00`, print setup on every sheet. Layout only: never count here.
- AI narrative only through `reports/narrative.py`: Gemini gets figures, activity titles and dates only
  (`for_ai=False` columns removed), the exact prompt goes in `ai_prompt`, a failure never stops the report.
- Template comments: `{# #}` on ONE line only (a multi-line one is printed on the page); otherwise `{% comment %}`
  (`config/tests/test_template_comments.py`).

## Frontend (Phase F1 onwards)
- Design (ASSUMPTIONS 413, after the UAT "too bright, spacing inconsistent, important buttons hard to find, no hierarchy"):
  the ORIGINAL identity (`docs/design/dashboard.png`, `login.png`, `logo.png`: navy -> blue gradient frame around a rounded
  light panel, frosted glass sign-in / public cards, pill buttons, Inter, the navy logo tile, the Dashboard's filled
  banner + "Next activity" card) made calmer. The teal / cream palette of 412 was rejected: never bring it back.
  Colours: **DEEP FOREST GREEN since ASSUMPTIONS 465** (459's green made darker and calmer; same layout and gradients
  as option B, 413), only between `OPTION START` / `OPTION END` in the `@theme` block of `frontend/tailwind/app.css`:
  frame `#0B3D24` -> `#24603F`, primary `#1A5C38`, link `#1E6B42` (one step lighter so links stay apart from body text),
  light text on the gradient `on-dark-muted` `#D4EEDD`, headline accent `on-dark-accent` `#B3DCC4`. Everything else refers to them (sidebar, focus ring,
  shadows, `.app-bg`, `.auth-bg`, `.welcome-banner`, `.spotlight`, `.date-tile-gradient`). Panel `#F4F6F9` (neutral light
  grey) with white cards; Tailwind's own slate scale. Status tokens `info` / `warning` / `success` / `danger` / `neutral`
  (+ `-soft`, `-line`); use them, not Tailwind `amber-50/200`, `red-50/200`, `blue-*`, `green-*`. Report / draft / form PDFs, the Excel
  header and the DOCX headings use `#1A5C38`; logo tiles (`static/img/`) = `docs/design/logo.png` recoloured by
  `docs/design/recolor_logo.py`: soft gold mark, off-white strokes on `#0B3D24` (466).
  Chart colours (status bar, `reports.dashboard_page.CATEGORY_COLORS`) are checked for colour blindness (dE >= 15).
  Measure every new colour pair (text 4.5:1, large text / icons / input borders / accent bars 3:1);
  `accounts/tests/test_staff_layout.py` recomputes them from the tokens. Desktop-first staff pages (1280 px+, usable at
  1024 px; below that the sidebar hides behind a menu button). Public pages (F3) must also work on phones.
- Pages are server-rendered views that call the existing services; HTMX only for partial updates (an HTMX request
  gets a partial template, `accounts.permissions.is_htmx()`). Never repeat a business rule in a template or in JS.
- Staff pages extend `templates/layouts/app.html` and pass `page_title` AND `page_subtitle` (the page's own one-line
  description; never a copy of another page's); sign-in and password pages extend `layouts/auth_split.html` (design
  `docs/design/login.png`); error pages extend `layouts/auth.html`.
  Sign-in pages: one full-screen gradient (`.auth-bg`, the frame tokens) and a frosted glass card (`.auth-card`: white 88% +
  20px blur, white 92% without backdrop-filter; inputs with the `line-strong` border), dark text inside; white text only
  on the gradient's dark part; at 1366×768 and 1440×900 the login page fits without scrolling (ASSUMPTIONS 257).
  The university is Caraga State University. The illustration is inline (`partials/login_illustration.html`;
  `docs/design/login-illustration.svg` is the unchanged reference, its bright accents calmed); its CSS animations end with
  the final picture as the natural state and are all off under `prefers-reduced-motion` (classes `anim`, `rise`; ASSUMPTIONS 253).
- App shell (`layouts/app.html`, ASSUMPTIONS 258, 413): the sign-in gradient is the frame (`.app-bg`, 135°, dark to 30%, so
  the whole sidebar stays on the dark part); the sidebar sits on it (white text, active = white 18% pill + white left
  indicator, hover = white 10%, count badge white with primary text, member in a `.sidebar-glass` card); the content is a
  light panel (`bg-panel`, 28px corners, 16px from the edges) that scrolls on its own, with the top bar inside it (review
  label, search, Ask AI as a secondary button, bell; never the page title). Buttons are pill-shaped (`.app-shell .btn`).
  Never give a vertical scroll box inside the panel its own rounded corners (Chromium drew a square over the panel's
  corner, ASSUMPTIONS 412): round a wrapper, scroll a square list inside it (a test scans the templates).
  Cards: 24px corners (`.card`), KPI cards 20px (`.kpi-card`), soft navy shadow `shadow-card`, `.hover-lift` on hover.
  White text only on the dark frame and the Dashboard's gradient blocks; buttons on those blocks are `btn-on-dark`.
- Type scale (413): page title 24 px bold (`.page-title`, one h1), section / card heading 18 px semibold (`.card-title` =
  `.section-title`), body 14 px (`text-sm`), caption 12 px (`.caption` / `text-xs`). No `text-[11px]` / `[13px]` / `[15px]`
  on staff pages (test). Big numbers are data; sign-in / public hero headlines are display text; public body 16 px.
- Spacing scale (413, enforced by `test_spacing_scale_in_every_template` / `_in_the_component_classes`): padding, margins,
  gaps and `space-*` only 4 · 8 · 12 · 16 · 24 · 32 px (steps 1 2 3 4 6 8; 48 / 64 px only as page gutters); never half
  steps (`-0.5`, `-1.5`, `-2.5`, `-3.5`), 20 / 28 / 36 / 40 px or `[..px]`. Page padding 16/24/32 px, card padding 24 px
  (KPI cards and list rows 16 px), 24 px between cards and below the page header, 16 px between repeated cards of one
  list and between KPI cards, 16 px card heading → content and between form fields, 8 px label → input, help text and
  between buttons. Exceptions: a field-input's icon clearance (`pl-10`, `pr-12`), `scroll-mt-*`, badge / tag inner 2 px,
  print / PDF templates, the Django admin.
- Page header (`layouts/app.html`): h1 + `page_subtitle`; `{% block page_actions %}` = the page's buttons (secondary first,
  the ONE primary last, rare / destructive ones in a "⋯" menu); `{% block page_header %}` replaces it (activity page,
  document page, New / Edit activity); `{% block page_description %}` (Dashboard: the date). A card never repeats the page title.
- Buttons (413): pills, 40 px (`btn-sm` 32 px), four levels: `btn-primary` ONE per page or card (the main action: page
  header top right, the bottom of a form, or a tab card's header); `btn-secondary` (outline) other actions and a list row's
  main action; `btn-ghost` (= `btn-tertiary`, `btn-icon` icon-only) minor actions; `btn-danger` = RED TEXT for Delete /
  Return / Remove / Deactivate, never filled, never the biggest button; solid red only to confirm (`.modal .btn-danger`, or
  `btn-danger-solid` on a confirm page). `btn-warning` is retired (a test forbids it). The activity page's Edit is
  secondary (each tab's main action is the primary). Page table: `docs/design/ui-revision/README.md` section 9.
- Needs attention / pending approvals stand out (413): `.has-accent` + `.accent-danger|warning|info` (4 px inset bar) on the
  Dashboard's Needs attention card (first after the filters; `DashboardPage.attention_tone`, its one primary =
  `attention_primary_index`, the first Review / Approve), the activity page's notice (+ count badge) and the approval KPI
  cards (`kpi_card.html` `alert=`) while something waits.
- Badges: tint + same-hue border; the five document states (Missing grey, Overdue red + icon, Waiting blue, Returned
  amber, Approved green) must stay distinguishable by colour (Missing stays grey, never red). Segmented controls
  `.segmented` / `.segmented-item` (+ `is-selected` or `aria-pressed`, pill); notices `.notice notice-warning|danger|info|success`.
  KPI cards: one structure (`components/kpi_card.html`: label row, number + badge on one baseline, optional note).
- Opt-in browser check after layout changes: `documents/tests/test_page_buttons_browser.py` (no overlapping or
  hidden buttons at 1366 / 1280 / 1024 / 390 px).
- `layout` (sidebar items, badges, unread count, Manila date) comes from `config.frontend`
  (one list of nav items, each with an optional `Permission`).
- Reuse the components in `templates/components/` (kpi_card, section_header + `.card`, badge, status_badge, button
  classes `btn btn-primary|secondary|ghost|danger`, empty_state, form_field, form_errors, pagination, toasts,
  progress_bar, date_tile, spinner, icon, modal (+ `remote=True` for HTMX-loaded content, `modal_header`), copy_button, choice_pills, options_editor, answer_field, file_drop,
  category_choice). Hover feedback: `.hover-lift` (cards), `.hover-row` (list rows), `.btn-arrow`
  (button whose arrow slides); movement only under `motion-safe` (ASSUMPTIONS 254). Icons only through `components/icon.html` (add Lucide 1.52.0 SVGs there).
  Every `<select>` is `field-input field-select` (one chevron, same right padding, fixed height shared with date inputs;
  never on `multiple`/`size` list boxes; a test scans the templates, ASSUMPTIONS 324). KPI cards are compact (325).
  Display filters: `{% load ui %}` (`config/ui_tags.py`: number, percent, rating, relative_time, ...).
- Everything is self-hosted (`static/vendor/VERSIONS.md`); never link a CDN (a test checks it).
- Tailwind v4: tokens in the `@theme` block of `frontend/tailwind/app.css` (no tailwind.config.js). A new app's
  `templates/` folder must be added there as an `@source`. Run `python manage.py tailwind build` after template
  changes and commit `static/css/app.css` (ASSUMPTIONS 235). In this OneDrive folder the CLI cannot write
  `static\css\app.css` itself ("EEXIST ... mkdir", only when the CSS changed): the build writes to a temporary file and
  copies it in (ASSUMPTIONS 449; manual steps under Commands). Text contrast at least 4.5:1, input borders 3:1.
- CSRF for HTMX: `hx-headers` on the staff layout only (never in `base.html`: public pages must not print a
  per-request token, ASSUMPTIONS 247). HTMX without login: 401 + `HX-Redirect` (`staff_login_required`).
- HTML error pages: `templates/errors/403|404|500.html` (500 is rendered without the request). `/api/` stays JSON.
- Dashboard (`/`, `reports.views.dashboard_page` + `reports/dashboard_page.py`): numbers only from
  `reports.services.dashboard()` (= the API) and existing services (ASSUMPTIONS 237–244). The spotlight card is chosen
  only by `reports.services.dashboard_spotlight()` ("Happening now" = `activities.services.happening_now()`, else S2's
  next; the load runs `apply_automatic_statuses()` first; ASSUMPTIONS 351).
- Activities pages (F2a, ASSUMPTIONS 261–269): `activities/page_views.py` (thin) + `activities/pages.py` (display only:
  filters, month grid, tabs, registration summary). The registration link and the amber notice come only from
  `pages.registration_summary()` (= `registration_closed_reason()`). Modals are a native `<dialog>` (`components/modal.html`);
  also `components/copy_button.html` and `components/choice_pills.html` (multi-select as pills). Screens: `docs/design/screens/`.
- Forms / Registrations / Evaluation tabs (F2b, ASSUMPTIONS 270–277): `registrations/page_views.py` (actions) +
  `registrations/pages.py` (display only). Attendance controls follow `attendance_closed_reason()`, the links button
  `evaluation_links_closed_reason()` (the same functions the services use). A locked form shows no edit controls,
  not even move up/down (271). The attendance sheet never shows emails or contact numbers. Participant-facing fields:
  `components/answer_field.html` (F3 reuses it). A scroll box with sr-only text inside must be `relative`.
- Attendance and evaluation links UI (2026-11-06, ASSUMPTIONS 275–276, 347–349): Registrations tab = one "Day"
  choice (ASSUMPTIONS 434; no "Confirmed by" any more) + row "Mark attended"/"Undo" (`row_action=mark:<id>`) + bulk buttons; before Ongoing only
  the `attendance_closed_reason()` text. Evaluation tab = `registrations/_evaluation_links.html` (explanation from the rules,
  counts, attendees who have not answered, resend). Activity page: `activities/_attention.html` below the title.
- Public pages (F3, ASSUMPTIONS 278–288, no login, phones first): `registrations/public_views.py` + `public_pages.py`
  (display/parsing only), templates in `templates/public/` on `layouts/public.html` (`.public-card`
  glass without hover lift, `.public-shell`: pill buttons, 44 px targets). Plain forms with CSRF + `novalidate`, no JS needed.
  Every public registration POST (HTML and JSON) goes through `registrations.public.guard_registration_request()`.
  Evaluation links: `services.evaluation_state()` is the one rule; the review step uses `services.check_evaluation()`
  (also inside `submit_evaluation`). Refusal cards show the service's reason, never the name or email. Token pages use
  `config.headers.private_token_page` (Referrer-Policy same-origin, never no-referrer: it breaks CSRF on the forms; noindex, no-store) and pass `private_page`. Footer contact:
  `TBI_CONTACT_EMAIL` (placeholder).
- Documents and certificates pages (F4, ASSUMPTIONS 290–300): `documents/page_views.py` + `documents/pages.py`,
  `certificates/page_views.py` + `certificates/pages.py`. Buttons follow `documents.services.allowed_actions()`; the four
  states (Missing / Waiting for review / Returned / Approved) come only from `documents.pages`. Return / replace / delete use
  the shared `documents/_dialog.html` (form loaded with HTMX, its own page without JS). Certificate row actions: one service
  call, refusals listed from `CertificateError.problems` (kept in the session for the next view of the tab,
  `certificates.pages.keep_problems`; certificate actions always redirect). A documents upload error re-renders the activity
  page with `activities.page_views.render_activity_page(..., extra)` (the address bar is fixed with `history.replaceState`). The certificate preview and
  `documents:view` (the document preview) are the only inline files. New components: `file_drop`. (Since 2026-11-11 the
  certificate tab's Sign-off actions are replaced by the Director's approval: see "Certificates tab" below.)
- Documents page (ASSUMPTIONS 352): default "By activity" (`documents.services.overview_activities` +
  `activity_document_overview` = `document_checklist()`'s rule for many activities, parity test; `document_state_counts`
  for the summary cards), "All documents" = the flat list. Filters in the URL; no rules in `documents/_activity_card.html`.
- Certificates page (ASSUMPTIONS 372): default "By activity (recommended)" = `certificates.services.certificates_by_activity`
  (newest activity first by END date then end time, `NEWEST_ACTIVITY_FIRST`; 10 ACTIVITIES a page, never split; counts per
  group), "All certificates (newest first)" (`?view=all`) = `list_certificates_newest`; search `?q=` = `search_q` (number,
  names, evaluation email, activity title). The API keeps `list_certificates`. View only. Rows built once per page
  (`pages._rows`): the query count must not grow with the number of activities (tested).
- The certificate number and the recipient's name open its preview (ASSUMPTIONS 457: `certificates:preview` on the
  Certificates page, the tab's large preview on the tab); the buttons stay.
- Certificates tab (ASSUMPTIONS 357–370, 373): the "Certificate approval" card (`pages.approval_panel`: `approval_state`'s
  states for everyone; the button only where the state offers approval; the primary "Approve certificates for this activity" + confirm dialog ONLY for
  can_approve_certificates, disabled with the reason when refused); "Apply the current design" for can_create_activity;
  Signatures (`pages.signatures_panel`); Certificate text (`pages.text_panel`, `certificates/_text_section.html`); the
  preview (`pages.preview_items`: exactly the list's certificates in the same order, printed name + "registered as", starts
  at the first row or `?preview=<id>`; no Approve button); the list (no checkboxes): Preview, Mark handed over, Resend,
  Retry, PDF, Evidence. S5 and the dashboard count ACTIVITIES that need certificate approval ("2 activities need
  certificate approval"); Needs attention: the signature reason or "Certificates need approval.". When approved work
  waits and qcluster is down, the tab says so (`pages.worker_notice`). Before Conducted (ASSUMPTIONS 420) the card shows the early states with
  "Prepare the certificates now" (secondary) or the approve button, and a sample preview card (`pages.sample_preview`)
  replaces the certificate preview.
- Activity page links (ASSUMPTIONS 362): every tab link, pager and in-tab link starts with `activity_url` (never `?tab=`
  alone). POST-only actions under `/activities/<id>/…` use `config.links.post_only_or_tab(tab)` instead of `require_POST`
  (a GET goes to that tab); every action ends on `/activities/<id>/?tab=<tab>` (`config.links.activity_tab_url`).
- Document page Back link (ASSUMPTIONS 359): list links add `?next={{ request|here|urlencode:"" }}` (`config.links`), and
  `documents.pages.back_link` accepts only internal paths (`is_internal_path`).
- Document preview (ASSUMPTIONS 329–330): Preview in `documents/_actions.html` opens the shared `#document-preview` dialog (HTMX,
  `documents.page_views.preview`): PDF iframe / image / "not available" + Download, kind from `preview_kind()` (confirmed stored type,
  never the name). The file comes only from `documents:view` (Download's login rule, inline, nosniff, stored bytes checked again), one of
  the `xframe_options_sameorigin` views (with `certificates:preview`, ASSUMPTIONS 358, and the two sample previews
  `activities:certificates_sample_preview` / `certificates:draft_sample_preview`, ASSUMPTIONS 420); everything else stays
  `X-Frame-Options: DENY`. No CSP is set; adding one must allow it.
- Reports, Assistant, Notifications and search pages (F5, ASSUMPTIONS 301–311): `reports/page_views.py` + `reports/pages.py`
  (form: quick dates, sections preset by type, the AI switch adds `ai_summary`; a pending history row polls `reports:row` every 4 s and
  stops when ready/failed or after 15 min), `assistant/page_views.py` + `assistant/pages.py`, `notifications/views.py` (`/notifications/`), `config/search.py`
  (`/search/`, the top bar's box: the lists' own services, 5 per group). **Model answers are untrusted:** render them only through
  `assistant.pages.answer_html()` (escapes everything FIRST, then only bold, italics, `#`–`###` as a bold line, bullet/numbered
  lists, `<br>` and our `[n]` links; ASSUMPTIONS 376); never `|safe`, raw HTML, links or images from the model. Widening the subset
  needs an owner decision and attack tests. A first question that fails removes its new chat (`services.discard_if_empty`).
- AI Assistant: "My chats" is 240 px and can be hidden (Alpine + localStorage `tbi.assistant.chats`, default open; phones
  start closed, ASSUMPTIONS 326, 439);
  its header holds only the heading and the hide button, "New chat" below (379). The typing bar is the shared compact
  `components/chat_box.html` + `static/js/chat_box.js` (ASSUMPTIONS 441, replaces 439's layout; the report generator uses
  it too): [box][Send] on ONE row; the box starts one line (44 px), grows to about 5 lines, then scrolls inside (an empty
  box is always one line); Send is a 44 px icon button on the right; the activity filter is in the chat header
  (`form="ask-form"`); the conversation fills the rest (at least ~70% of the panel). Enter sends, Shift + Enter new line,
  Ctrl / Cmd + Enter also sends, phones: Enter = new line; counter only from 1,800 of 2,000; below 1024 px the panel is
  `h-dvh` (only the messages scroll). Send disabled
  while empty/waiting (374); the chat follows new messages only while at the bottom, else "Jump to latest" (375). Only the keyboard
  and scrolling are Alpine (opt-in browser test `assistant/tests/test_chat_browser.py`). Each row's "⋯" menu opens the page's shared
  Rename / Delete dialogs (data attributes, never titles inside JS); both POST and end on the open chat (`current`) (377).
  The page fits the window from 1024×600 (`fit-screen:` / `short-screen:` variants in `frontend/tailwind/app.css`; overrides
  the `panel_scroll` and `main_class` blocks of `layouts/app.html`, which other pages leave at their defaults) (380).
- Admin Console (F6, ASSUMPTIONS 320–322): `accounts/console_views.py` + `accounts/console_pages.py`, `templates/console/`, all
  `permission_required(MANAGE_USERS)`. Members through `accounts.services` (`list_members` for the list), designs through
  `certificates.services` (no delete URL, ever; the default signatories are shown read only, ASSUMPTIONS 363), System status through `accounts/system_status.py` (read only; never calls Gemini, never
  shows a secret; the PDF check goes through `get_renderer()`).
- Enter never submits a long staff form (ASSUMPTIONS 450): mark the form `data-enter-submit="off"`
  (`static/js/form_keys.js`, loaded by `base.html`; a textarea still makes a new line, buttons and the chat box are
  untouched). Marked: activity New / Edit, field editor, certificate text, generator New draft, Submit to the Director,
  Assign, Signatories add / edit, paper-sheet rows, staff walk-in. Never on login, search boxes or public pages.
- Signatures (ASSUMPTIONS 453): `public/_signature_field.html` shows three equal tiles (Draw / Upload a picture / Type
  my name) with one line of help each; the staff "Mark attended" dialog keeps Draw / Type.
- Modals: always `<dialog class="modal">` (centred by `.modal`: fixed, inset 0, `margin: auto !important`, max 85dvh,
  scrolls inside; never give a dialog margins). Browser check, opt-in: `BROWSER_TESTS=1`, `config/tests/test_modals_browser.py`
  (ASSUMPTIONS 343).
- Accessibility: real `<button>`/`<a>`/`<label>`, visible focus, `aria-label` on icon-only buttons, a text table or
  list for every chart, an empty state for every list, a loading indicator (`htmx-indicator`) for HTMX swaps.

## Business rules (enforce in services.py, not in views)
- Registration closes at `max_slots` or `registration_deadline`, or when the TBI closes it by hand (ASSUMPTIONS 427).
  No approval step: everyone who registers is in. Walk-ins register at the QR check-in (ASSUMPTIONS 434) or through the
  staff "Add a walk-in" (ASSUMPTIONS 455: `registrations.attendance.add_walk_in_by_staff`, Ongoing, an activity day, the
  same checks + signature + privacy consent, today's attendance "staff", History "Walk-in").
- Evaluation opens after the activity's `end_date`, only for registrations with
  `attendance_confirmed = True` (attended at least one day, ASSUMPTIONS 434), and closes at `evaluation_deadline`.
  Never anonymous.
- A certificate is emailed only when its status is Approved, its delivery method is email,
  and its evaluation has been submitted. Participants get a Certificate of Participation by
  email; resource persons get a Certificate of Appreciation in hard copy.
- Every activity document (any review state), generated report and approved submission gets embeddings (owner decision,
  ASSUMPTIONS 438); answers show each source's review state. Answers must cite source files. Questions
  about what is missing are answered from database checks, not from documents.
- Every edit to an ACTIVITY writes an ACTIVITY_AUDIT_LOG row with the field name and the
  readable old and new values.
- Required-document reminders go to the activity's creator as an in-app NOTIFICATION (a flagged Draft's Activity Design /
  Request Letter also to every active Director, ASSUMPTIONS 417). Never create the same reminder twice.

## Working rules
- Business logic goes in each app's `services.py`. Keep views thin.
- API views return `config.json.JsonResponse` (never Django's directly), so date-times are shown
  in Manila time with the offset (`+08:00`), not UTC.
- The client IP comes only from `config.network.client_ip()` (`TRUSTED_PROXY_HEADER` behind a proxy).
- Request values meaning true/false go through `config.parsing.parse_bool()` (true/false only, else 400).
- Lookup lists for the frontend come from `/api/lookups/` (`config/lookups.py`). Master data and role
  flags are managed only in the Django admin (no Admin Console screens for them), except can_approve_documents and can_approve_certificates, which
  the Admin Console roles screen also switches (ASSUMPTIONS 344, 357).
- Numbers about evaluations (also one activity's, `/reports/api/activities/<id>/evaluation/`) come
  from `reports/metrics.py`.
- Write pytest-django tests for every business rule (`<app>/tests/test_*.py`).
- Tests run in parallel (pytest-xdist, `pytest.ini`): each worker has its own test database, `tmp_path` media
  folder and an empty in-memory cache per test (root `conftest.py`). Never share state between tests (module
  globals, files outside `tmp_path`, fixed ports); after a migration change run `pytest --create-db` once.
- Tests never depend on the real time of day: pass `now=` or use the `clock` fixture (root conftest); a deadline
  "later today" is the end of the day, never "now + N hours" (ASSUMPTIONS 289).
- Never put secrets in code. Never commit `.env`.
- Use clear names that match the ERD. Use type hints and short docstrings.
- After each step, report what changed, how to run it, and what to check. Then stop.
- Don't commit unless asked.

## Roadmap (one step at a time, only when asked)
0. Project setup — done
1. Models matching the ERD, constraints, admin — done (review changes applied)
2. Seed data command + fake demo data command (safe to run twice) — done
3. Staff login, role permissions, first-sign-in password change — done
4. Activities, status changes, audit log — done (incl. many categories per activity)
5. Public registration, attendance, evaluation flow — done
6. Documents, checklist, reminders (Django-Q2 scheduled task) — done
7. Startups module with a mock StartupProvider — done (removed 2026-11-26, ASSUMPTIONS 458)
8. RAG pipeline: parse, chunk, embed on approval, retrieve, answer with sources — done
9. Certificates (WeasyPrint), sign-off flow, automatic emails — done
10. Reports and dashboard numbers — done
- Backend review before the frontend (2026-10-23): batch 1 (ASSUMPTIONS 214–224) and batch 2 (225–232) applied.
- Frontend F1 (2026-10-24): design foundation, staff layout, login pages, dashboard, error pages (ASSUMPTIONS 233–254).
- Restyle (2026-10-25): login gradient + glass card (257), app shell frame + dashboard layout (258).
- Dashboard polish (2026-10-27): full-width KPI row, compact dates (`date_span`), 2-line upcoming titles (259).
- Faster tests (2026-10-27): pytest-xdist, 2 workers, kept test databases, fresh cache per test (260).
- Frontend F2a (2026-10-27): Activities list + calendar, create/edit, activity page with Overview and History (261–269).
- Frontend F2b (2026-10-27): Forms, Registrations and Evaluation tabs, attendance sheet (270–277).
- Frontend F3 (2026-10-27): public pages: open activities, registration, evaluation with review step, startup set password (278–288; set password removed, 458).
- Tests and the time of day (2026-10-28): fake clock, walkthrough fix (289).
- Frontend F4 (2026-10-28): documents tab, repository + review queue, document page, certificates tab and page, links (290–300).
- Frontend F5 (2026-10-28): reports page with polling, AI assistant chat, startups pages (removed, 458), notifications page, global search (301–311).
- Frontend F6 (2026-10-28): startup portal pages (removed, 458) and the Admin Console (members, roles, certificate design, system status) (312–323).
- UI polish (2026-10-29): shared select style, compact KPI cards, collapsible My chats panel (324–326).
- Documents at creation + preview (2026-10-30): optional documents on the New activity form, in-page document preview (327–330).
- System Administrator (2026-10-31): role renamed, no can_create_activity, never both flags, audit log, SYSTEM sidebar (339–340).
- Category + share (2026-10-31): preselected single category, Share card with QR codes, general evaluation link (331–337).
- Excel report layout (2026-10-31): title block, real Excel tables, formats, totals, print setup, Report info (338).
- Activity cards (2026-11-01): card dialogs with the card's activities, one "open for registration" rule, dev-mode email messages (77, 341–342).
- Document approval (2026-11-05): ROLE.can_approve_documents (Director only), self-approval, review notifications, roles screen switch (344).
- Times and automation (2026-11-06): start/end time, automatic status, needs attention, automatic evaluation links, attendance marker (345–350).
- Happening now + documents by activity (2026-11-06): dashboard spotlight, Documents page cards by activity (351–352).
- Grouped list + link requests (2026-11-08): grouped Activities list with follow-up actions, Back/Forward filter fix,
  evaluation link request log, HMAC rate-limit keys, two Needs attention items (353–356).
- Certificate approval (2026-11-11): Director-only approval per activity (can_approve_certificates), statuses Generated →
  Approved → Issued, in-system preview with signatures, regenerate, failed send + Resend, S5 by activity, document Back
  link (357–360).
- Approvers and signatures (2026-11-12): Director, both Project Heads and the System Administrator approve and add
  signatures on the Certificates tab (nullable signature image, PNG/JPG), large preview with Previous / Next, one Needs
  attention line, new-activity notification to the Director (361).
- Automatic certificates (2026-11-12): created by the System at Conducted (and attendance marked later, 5-minute
  catch-up), computed "ready for approval", Approve on the preview + "Approve all ready certificates", Apply the current
  design, ready-only counts, undo attendance deletes a waiting certificate, tab URL fixes, Issued preview = sent copy,
  `?v=` + no-store (362).
- Signatories per activity + reissue (2026-11-13): a list of signatories with free-text positions and versions, left/right
  per activity (ACTIVITY_SIGNATORY), defaults, Signatories page, impact dialog; "Issued with an old signature" and reissue
  (`reissued_at`), informational Needs attention line (363–364).
- Who signs + titles (2026-11-14): "Who signs the certificates" on the activity form, "Title on this certificate"
  (stored on each certificate), the system sticks to the defaults, white backgrounds removed with a preview, linked
  versions + "Use the current version", the real reason an Approved certificate has no PDF + Retry (365–368).
- Approval per activity + certificate text (2026-11-14): one approval per activity stored on ACTIVITY, automatic approval
  and email after each later evaluation, cancelled by any change to what is printed; editable wording (CERTIFICATE_TEXT,
  placeholders, default + per activity, live preview); invitation link and failed-invitation message (369–371).
- Certificates page by activity (2026-11-14): newest activity first, groups with the approval state and counts, "All
  certificates (newest first)", search box, no Activity column in a group, nothing cut off (372).
- Approval state (2026-11-15): "Needs approval" only while certificates wait, otherwise a grey "Not approved — new
  certificates will wait for approval"; counts unchanged; formula-like titles confirmed as plain text and Excel text (373).
  Then "All certificates issued (N)" and "no certificates yet" states without any approve button (373 note).
- AI Assistant chat (2026-11-15): Enter to send, auto-scroll + "Jump to latest", a safe Markdown subset in answers (replaces 305),
  delete and rename chats, titles generated in the background (Django-Q2), "My chats" heading never cut off (374–379). Then the page
  fits the window: no page scroll from 1024×600, only the messages and the chat list scroll (380).
- AI Assistant routing and files (2026-11-16): routing by our code, activities by period (Manila, Monday–Sunday weeks,
  drafts only when asked), find files, source file cards with Open / Download, works without the Gemini key for these,
  path log (381–383). No database or ERD change.
- Describe the report (2026-11-16): "Fill in the form" on Reports → New report from a typed request, Gemini reads only,
  every value checked, `parse_range` (quarters, halves, month ranges) in Manila, 30 per hour (384). Then the chat-like
  card: prompt box, example chips, summary card, "More settings"; multi-line `{# #}` fix + test. No database or ERD change.
- Report PDF layout (2026-11-16): landscape A4, fixed column widths, one Date column, compact time, nothing cut off; opt-in
  real-WeasyPrint layout test with demo data (385). No database or ERD change.
- Other documents (2026-11-16): Invitation Letter optional (data migration documents/0003, one DOCUMENT_TYPE row), "Other"
  type with a required title, seed_data create-only rules, "Upload other document" + grouped dropdown (386). Then the
  Accomplishment Report optional too (documents/0004) and document rows that never squeeze the title (387). No ERD change.
- Admin Staff rights (2026-11-16): create and edit activities and approve certificates (seed defaults, create-only),
  roles screen switch for can_create_activity, "View Only (test)" role in tests (388). No database or ERD change.
- Delete activity + My profile (2026-11-16): can_delete_activities (System Administrator), refused with real records,
  ACTIVITY_DELETION record, certificate number sequence; My profile (name, position, password), POSITION table (389–390).
  Database: accounts 0007–0008, activities 0008, certificates 0015–0016; 34 tables.
- Client review version (2026-11-16): Docker Compose production setup, written for one Azure VM but never used there (only
  the Nov 17 UAT used it, once, on the laptop through a Cloudflare quick tunnel) (Caddy HTTPS, gunicorn, qcluster, pgvector), release
  step, deploy checks, token-free logs, noindex/robots, "Review version" label, privacy notice + required consent checkbox,
  startup sync switch, create_first_admin / create_review_startup (both startup parts removed, 458), Gelasio font, backups, docs/DEPLOY.md (391–398).
  No database or ERD change.
- Corrections after UAT, review round 1 (2026-11-17, NAVIGATU comments): quarterly / semi-annual / annual period presets with a
  Year choice and period titles and file names (399), participants by category per activity (400), evaluation summary per
  activity (401), one participant's evaluation for can_create_activity only (402). No database or ERD change, no migration.
- Display redesign after UAT (2026-11-18): participants by category as a donut on the Overview (403); one participant's
  evaluation with average, rating dots, answer cards, collapsed contact details, portrait PDF (404). No database change.
- Documents after UAT (2026-11-18, NAVIGATU): Activity Design and Request Letter required on the New activity form, needed
  before Scheduled, never overdue once uploaded (405); every upload waits for the Director, own uploads self-approved (406);
  Signatories rows no longer squeezed (407). Database: activities 0009 (`ACTIVITY.creation_documents_required`); 34 tables.
  Then (2026-11-19) Documents page buttons never cover the State badges, checked at 1366/1280/1024/800/390 px (408); new
  activities created as Scheduled, registration closed until the form is marked ready ("Open registration") (409).
  Database: also registrations 0008 (`FORM_TEMPLATE.ready_at`).
  Then their titles are required on the New activity form (`creation_title_error`; the Documents tab keeps
  the title optional) (410).
- UI revision after the UAT (2026-11-20, NAVIGATU tester: too bright, spacing, button hierarchy): same identity (gradient
  frame, floating panel, glass, pills) with a calmer gradient (#22378F → #5E86C0) and calmer tokens, softer badges, one
  spacing scale, four button levels, a page header with each page's own description, one KPI card structure; fixes: input
  border contrast, Members row, Roles switches and headers, Documents columns, 390 px overflow (411). A flat redesign was
  tried and rejected by the owner the same day; then the frame got darker (#1F2F6E → #41598C), the dashboard blocks became
  white cards, only primary buttons stay solid, and the Dashboard / Overview grids were rebalanced. No database, URL or permission change.
- Colour palette after UAT (2026-11-20, owner; defense Dec 9; REPLACED by 413 on 2026-11-21): Teal Waters / Glacial Sky / Morning Mist / Spring Meadow replace
  the blue (412): tokens in `@theme`, gradient #204654 → #2F6170, a separate link colour, softer badges (Missing stays grey),
  chart colours checked for colour blindness, logo tiles re-exported on Teal Waters, report PDF / Excel in Teal Waters, the
  panel-corner square on the activity page fixed. Same layout; no database, URL or permission change.
- Back to the original design, calmer (2026-11-21, owner after the UAT): the teal / cream palette (412) removed; the
  original gradient frame, filled dashboard blocks and navy logo in option B (`#1E2F73` -> `#3B8AA6`, primary `#2A4494`),
  neutral grey panel, softer status colours, type scale, red-text destructive buttons, one primary per page or card,
  Needs attention / pending approvals with an accent bar (413, Part 1). Part 2: every template on the spacing scale
  (650 off-scale uses in 146 files) + template scan tests. No database change.
- Privacy retention (2026-11-21, team decision): data "kept on the researchers' computer until you ask for it to be
  deleted" replaces "deleted no later than November 30"; notice version November 21, 2026; docs no longer say the review
  version ran on Azure (414). Text only.
- No deployment (2026-11-21, team): all further testing and the defense demo run only on the researchers' laptop; no
  Azure, no Cloudflare tunnel, no public address; DEPLOY.md's guides labelled "not used" (415). Docs only.
- Activity Design 5-day rule (2026-11-21, NAVIGATU): due 5 days before the start (was 10), like the Request Letter; seed -5
  (create-only), guarded data migration documents/0005 (only start_date / -10 -> -5, reversible), demo workshop starts in
  4 days so an overdue Activity Design still shows (416). No schema or ERD change.
- Create as Draft / Scheduled (2026-11-21, NAVIGATU UAT): the New activity form's "Create as" (default Draft), Activity Design
  and Request Letter optional (Scheduled needs both, through `change_status` in the same transaction), refusal under the
  field, typed values kept and files to re-choose named; Draft reminders for those two types to the creator and the
  Director; dashboard numbers unchanged (417, amends 405 and 409). No database, ERD or migration change.
- Signatories by the Director only (2026-11-21, NAVIGATU UAT): new ROLE flag can_manage_signatories (Director only; roles
  screen switch, audit line, amber note; never with can_manage_users) for the signatory list, signature images, defaults,
  the Signatories page and "Add a person"; choosing an activity's signatories and approving unchanged (418).
  Database: accounts 0009 (column) + 0010 (guarded data step); ERD: ROLE.can_manage_signatories; still 34 tables.
- Evaluation links before the end (2026-11-21, NAVIGATU UAT): the 5-minute job also sends the first links while the
  activity is Ongoing, from `EVALUATION_LINK_HOURS_BEFORE_END` (3) hours before the end inside the evaluation window; a
  History row by System per run that sent links; the Evaluation tab says "Evaluation links were sent automatically on …
  to N attendees", Resend stays (419). No database, ERD or migration change.
- Prepare certificates before Conducted (2026-11-21, NAVIGATU UAT): the New form's optional "Prepare the certificates now"
  (closed by default; signatories, titles, custom text, sample preview with "Juan Dela Cruz"), the Director (can_manage_signatories
  + can_approve_certificates) told once, early approval from the tab, certificates created already approved at Conducted,
  cancel rules also for the activity's printed details, resource persons and the design (420; notes on 365, 369, 373).
  Database: activities 0010 (`ACTIVITY.certificates_prepared_by` / `_at`); ERD: those two columns; still 34 tables.
- Only the Director approves certificates (2026-11-21, NAVIGATU UAT): seed can_approve_certificates for the Director only
  (create-only, no data migration); approve, reissue and the default text stay with the flag; Retry and signature images
  also for can_create_activity; "ready for your review" to can_approve_certificates; new "waiting for your approval"
  notification once per activity (421). No database or migration change; ERD: the ROLE note only.

- NAVIGATU UAT round 2 (2026-11-22): typed dates and times on the activity form (422); optional evaluation deadline (423);
  participant mix with NAVIGATU's guideline on the Overview, the Dashboard and Needs attention (424); payment documents for
  the Supply Office (Activity Report, Attendance Sheet, Event Photos; due end + 5, only after Conducted, new types only for
  activities ending from 2026-11-22) + "Download payment packet" (425). Database: activities 0011
  (evaluation_deadline nullable), documents 0006 (data). ERD: ACTIVITY.evaluation_deadline nullable, DOCUMENT_TYPE.name
  note; still 34 tables.
- NAVIGATU UAT round 2, part 2 (2026-11-24): Designation / Position and Office / Agency on every registration (426); close /
  reopen registration by hand (427); activity objectives (428); the member's POSITION printed under "Prepared by", set by
  the Admin too (429, no new column); the per-activity Accomplishment Report type inactive (430). Database: activities 0012,
  registrations 0009 + 0010 (data), documents 0007 (data). ERD: ACTIVITY.objectives, ACTIVITY.registration_closed_by_hand,
  REGISTRATION.designation, REGISTRATION.office_agency; still 34 tables.
- NAVIGATU owner decisions (2026-11-24): only the Director (can_approve_certificates) chooses an activity's signatories and
  titles (service rule, read only for everyone else; text editing and preparing unchanged; a text change after approval
  cancels it); no "Create as": both creation documents = Scheduled at creation, a Draft is Scheduled by the System when the
  last one is uploaded (creator notified, `activity_scheduled`) (431). No database, migration or ERD column change; ERD
  notes only.
- Activity budget (2026-11-24, NAVIGATU UAT): fund source + account, budget lines with server totals, Overview Budget
  card, budget by fund source in the Accomplishment report, assistant budget answer (433). Database: activities 0013
  (FUND_SOURCE, BUDGET_CATEGORY, BUDGET_LINE, ACTIVITY.fund_source / fund_account) + 0014 (data); 37 tables.
- QR attendance (2026-11-24, NAVIGATU UAT): attendance per day with a QR check-in (1 hour early), signatures (draw /
  upload / typed, required, deleted after the forms are kept or 1 year), walk-ins, "I can no longer attend", the
  generated Attendance and Confirmation of Attendance forms (approved copies, payment documents), check-in email, the
  assistant reads every file (434). Database: registrations 0011 (schema) + 0012 (data) + 0013 (drop
  confirmation_method / attendance_marked_*), documents 0010 (data); 39 tables. ERD: PARTICIPANT_SIGNATURE,
  ATTENDANCE_DAY, REGISTRATION.registration_source / cancelled_at.
- Participant photos (2026-11-25, NAVIGATU UAT): up to 5 photos / PDFs on the evaluation's review step, EXIF / GPS removed,
  staff-only view, "Use in reports" (default off, who and when), never documents, removed with the activity; privacy notice
  version November 25, 2026 (435). Database: registrations 0014 (EVALUATION_ATTACHMENT); 40 tables. ERD: that table.
- Browser checks fixed (2026-11-25): budget lines as grid rows / cards (container query, nothing scrolls sideways), Members
  table in three columns (actions always visible), the modal check uploads a needs_review document to test Return (436).
  Layout and tests only.
- Director approvals (2026-11-25, NAVIGATU UAT): "For your approval" inbox + Dashboard card, unapprove (certificate
  approval, submissions, reviewed documents), rename documents and form-edit History, Submit to the Director with a
  stamped PDF signature and save to documents, assign work with permission for that task only and "on behalf of"
  logging (437). Database: approvals 0001-0002, accounts 0011-0012, activities 0015, certificates 0017, notifications
  0003-0004; 43 tables. ERD: SUBMISSION, SUBMISSION_EVENT, WORK_ASSIGNMENT, ROLE.can_assign_work,
  CERTIFICATE_SIGNATORY.member_id, ACTIVITY_AUDIT_LOG.on_behalf_of_id, NOTIFICATION.submission_id / work_assignment_id.
- AI Assistant reads every file (2026-11-25, NAVIGATU UAT, Part 1 of "make their work easier"): documents in every review
  state, generated reports and approved submissions indexed, state on every source card, OCR of scans with Gemini
  ("Read this scan with AI" for attendance scans, never Event Photos, never in the backfill) (438); record tools for
  attendance per day, registration counts, the mix, evaluation numbers and what waits for approval, a participation
  route, the bigger shared chat box (Ctrl + Enter, phones) (439); cancelled registrations not counted as registered in
  reports (440). Database: assistant 0003 (DOCUMENT_EMBEDDING / AI_MESSAGE_SOURCE: document nullable + generated_report_id
  + submission_id, exactly one), documents 0011 (DOCUMENT.ai_scan_allowed_by_id / _at); still 43 tables.
- Report generator (2026-11-26, Part 2): the AI Assistant's compact chat bar, conversation ~70%+ of the panel, filter in
  the header (441); the report generator with versions, the numbers rule, DOCX / PDF, save / submit (442); paper sheets
  read by the AI and confirmed by staff (443); the Activity Report after NAVIGATU's sample (444); the Evaluation Summary
  per activity and per period (445). Database: reports 0002 (six tables); 49 tables.
- Owner feedback before the user testing, Part 1 (2026-11-26, branch prompt-7): Enter never submits a long form (450);
  Trust Fund (451); close / open the evaluation by hand (452); three equal signature choices (453); QR check-in until
  60 min after the start (454); staff "Add a walk-in" (455); no Director-to-self actions (456); certificate number and
  name open the preview (457); the startup portal, Navigatu sync and Startups pages removed, a Chapter 5 recommendation
  (458); green theme (459). Database: activities 0016 (ACTIVITY.evaluation_closed_by_hand + TRF name), registrations
  0015, notifications 0005, startups 0003 (STARTUP dropped); 48 tables.
- Owner feedback before the user testing, Part 2 (2026-11-26, branch prompt-7): all the Director's work assignable, two
  kinds without an object, "May stamp my signature" (460); one Reports page with notes / files for the figures reports
  and one past-reports list (461); the activity's Reports tab (462); For payment per activity with Generate / Upload on the
  Dashboard, the Documents page and the activity's payment group (463). Database: approvals 0003
  (WORK_ASSIGNMENT.allow_signing, two kinds), reports 0004 (GENERATED_REPORT.notes, REPORT_ATTACHMENT.generated_report_id,
  draft_id nullable); still 48 tables.
- User testing day (2026-11-26, branch testing-fixes): `seed_testing --reset` fills a separate testing database
  (`DATABASE_NAME`, `MEDIA_DIR`) with every state, nothing emailed, `@example.com` never emailed (464); deep forest green
  (465); the logo recoloured (466); the Reports page in three steps, the fill-in box removed (467); Assign where the
  Director's work happens + a general "Assign work" (468). No database change, no migration.
- Accomplishment Report + draft letters (2026-11-26, Prompt 7, branch prompt-7): DTI / partner agencies as MSMEs
  confirmed; `tailwind build` via a temporary file (449); the Accomplishment Report per quarter / half / year in the
  generator (446) with confirmed paper Attendance sheets per day (447); the draft Request Letter and Activity Design from
  a Draft / Scheduled activity or typed details, never saved to the documents (448). Database: reports 0003 (kind
  choices, the REPORT_DRAFT check constraint); still 49 tables. ERD: REPORT_DRAFT.kind / activity_id / options notes.
- Testing fixes (2026-11-24): time boxes typed freely (11:00, 1100, 1:30, 130, 9), tidied on leaving, AM/PM never
  overwritten; uploads are approved copies (DOCUMENT_TYPE.needs_review, default off), replace / delete by the uploader or
  the Director, History + audit (432). Database: documents 0008 (column) + 0009 (data). ERD: DOCUMENT_TYPE.needs_review.
- Documents follow-up (2026-11-28, owner): colour key beside the checklist, flagged Drafts in the overdue count, one
  Dashboard list of missing / waiting / returned documents with activity and status filters, returned or unapproved
  documents (approved copies too) checked again after a new upload or replace (472). No database change, no migration.
- Letterhead and defense data (2026-11-26, owner): the CSU letterhead on every office-style PDF, sample line on by
  default, F. Overall Assessment, budget in words (469); `seed_defense` (invented year of data, letterhead documents,
  `@demo.example.com`, only with the flag on a "test" / "demo" database) (470); the testing site on the shared database
  server (471). No database change, no migration.

## Client review version: deployment files (ASSUMPTIONS 391–398, 415, 471, `docs/DEPLOY.md`)
- THE TESTING SITE (ASSUMPTIONS 471, amends 415): the laptop version + `deploy/docker-compose.shared-db.yml` (`uat`
  function with three -f files, behind a Cloudflare quick tunnel): no db container of its own; release / web / worker use
  the development Postgres container (`csu_tbi_db`) through `host.docker.internal`, database `POSTGRES_DB=csu_tbi_testing`
  (uat.env), uploads in the volume `testing_media`. No Windows `qcluster` / `runserver` on `csu_tbi_testing` while it is
  up. Mock data: `uat exec web python manage.py seed_defense --yes-this-is-a-test-database`. Still never suggest Azure.
- NO deployment (team decision 2026-11-21, ASSUMPTIONS 415): all further testing and the defense demo run ONLY on the
  researchers' laptop; no Azure, no Cloudflare tunnel, no public address. The Nov 17 UAT ran once on the laptop (Docker
  project `csu_tbi_uat`, `deploy/docker-compose.laptop.yml`, `Caddyfile.laptop`) behind a Cloudflare quick tunnel; its
  database and backups stay on the laptop (privacy notice, 414). The Azure VM guide (Azure for Students, B2ats v2, ~1 GB)
  and the tunnel guide stay in DEPLOY.md as optional sections labelled "not used". No Railway. The files below still
  exist and are tested; keep them working, but never suggest deploying.
- `Dockerfile` (requirements.txt only; Pango, DejaVu, Gelasio from `deploy/fonts/gelasio/`, tzdata; user `app`) and
  `deploy/docker-compose.prod.yml` (db never published, release → web (gunicorn) + worker (qcluster), caddy = HTTPS + /static/).
  Always run compose through `deploy/compose.sh` (server `.env` at `/opt/csu-tbi/.env`, root only). Scripts in `deploy/`
  (committed, LF line endings via `.gitattributes`; run them with `sh`), never `tools/`.
- Server-only settings come from env: `BEHIND_HTTPS_PROXY` (proxy SSL header + short HSTS), `CSRF_TRUSTED_ORIGINS` from an https
  SITE_URL, `REVIEW_VERSION_LABEL`
  (`config.frontend.review_label`), `Q_CLUSTER_WORKERS`. `config/checks.py` runs in `check --deploy` (release step).
- Every response has `X-Robots-Tag: noindex` (`config.headers.NoIndexMiddleware`); `/robots.txt`, `/healthz/` in `config/views.py`.
- Logs never contain link tokens: `config.logfilters.HideTokensFilter` on the console handler. No access logs (Caddy, gunicorn).
- Every email carries `SITE_URL` (also certificate and password-changed emails; tested in `accounts/tests/test_review_clean_seed.py`).
- Clean database: `seed_data` only, `create_first_admin` (interactive, once).

## Setup: WeasyPrint on Windows (once per machine)
WeasyPrint needs the Pango/GObject system libraries (the pip package alone fails with
`cannot load library 'libgobject-2.0-0'`). Install them with MSYS2:
```powershell
winget install --id MSYS2.MSYS2 -e                                          # installs to C:\msys64
C:\msys64\usr\bin\bash.exe -lc "pacman -Syu --noconfirm"                    # run again if it asks for a restart
C:\msys64\usr\bin\bash.exe -lc "pacman -S --noconfirm mingw-w64-x86_64-pango"
setx WEASYPRINT_DLL_DIRECTORIES "C:\msys64\mingw64\bin"
```
Then **close VS Code and open a new terminal**: a terminal opened before `setx` does not see the
variable (same for `runserver` and `qcluster`, which renders the PDFs). Check with
`python manage.py check_pdf`. Tests never need Pango (the renderer is faked).

## Commands
```powershell
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt           # what the app needs to run (the server needs only this)
pip install -r requirements-dev.txt       # development: also pytest, pytest-django, pytest-xdist and Playwright
python -m playwright install chromium     # once, development only: the browser for page screenshots
python manage.py tailwind install         # once: the pinned Tailwind CLI into tools/ (checked by SHA-256)
python manage.py tailwind build           # static/css/app.css (after template changes; commit the result; writes %TEMP% then copies, ASSUMPTIONS 449)
# The same by hand, when the command cannot run (OneDrive: the CLI fails with "EEXIST ... mkdir ...static\css" when it
# writes there itself, so it writes to %TEMP% and the file is copied in):
#   $out = Join-Path $env:TEMP "tbi-app.css"
#   & .\tools\tailwindcss-v4.3.3.exe -i frontend\tailwind\app.css -o $out --minify
#   Copy-Item $out static\css\app.css -Force
python manage.py tailwind watch           # rebuild on every template change while working (Ctrl+C stops)
docker compose up -d
python manage.py migrate
python manage.py createcachetable   # once: table for login lockout counters
python manage.py seed_data      # lookups + Admin account (SEED_ADMIN_* in .env); safe to rerun
python manage.py seed_demo      # DEMO ONLY, fake data, needs DEBUG=True; safe to rerun; one account per role
# USER TESTING ONLY (ASSUMPTIONS 464): in .env DATABASE_NAME=csu_tbi_testing and MEDIA_DIR=media_testing first, never on
# the development database. EMPTIES the connected database and uploads folder, prints the accounts and passwords:
python manage.py seed_testing --reset --checkin-start 13:00 [--testing-date 2026-11-26] [--skip-ai-index]
# FINAL DEFENSE / TESTING SITE ONLY (ASSUMPTIONS 470): EMPTIES the connected database (name must contain "test" or "demo")
# and uploads folder, then a year of INVENTED data on the CSU letterhead (@demo.example.com, no passwords: changepassword):
python manage.py seed_defense --yes-this-is-a-test-database [--today 2026-12-09] [--index]
python manage.py changepassword director@demo.example.com   # give a demo account a password (typed, never stored)
python manage.py setup_schedules          # once (safe to rerun): 7:30 indexing, 8:00 reminders, 8:30 certificate retry, every 5 min statuses + evaluation links (also 3 h before the end)
python manage.py send_document_reminders  # run the reminders once by hand (testing)
python manage.py index_documents          # index files not indexed yet, no OCR (--document / --report / --submission <id>: re-read one, scans included)
python manage.py check_gemini             # models in use (and where from), models the key can use, tiny real calls
python manage.py check_pdf                # WeasyPrint renders a test PDF in memory: OK or the exact error
python manage.py send_test_email you@example.com [--smtp]   # one test email (--smtp: really send it, even in DEBUG)
python manage.py create_first_admin       # SERVER: the first System Administrator of a clean database (asks; once only)
python manage.py retry_certificates       # render/issue ready certificates and send unsent emails now (the 8:30 retry)
python manage.py purge_participant_signatures   # delete the signatures that are due now (the 7:45 job, ASSUMPTIONS 434)
python manage.py make_sample_certificate_images <folder>    # DEMO: invented background + 2 signatures (PNG)
python manage.py certificate_walkthrough <step> ...         # DEMO ONLY (DEBUG): certificate flow step by step (approve = as the Director)
python manage.py show_dashboard [--start --end --activity-type]   # dashboard numbers as JSON (same as the API)
python manage.py generate_report --type accomplishment --format pdf --start 2026-01-01 --end 2026-06-30   # build now (--report <id>: a pending one)
python manage.py qcluster       # background worker (separate terminal; works on Windows; Ctrl+C stops)
pytest                                    # all tests, 2 workers in parallel (pytest.ini) on the kept test databases (--reuse-db)
pytest activities                         # one app (or a file: pytest activities/tests/test_services.py)
pytest -n 0 -x activities/tests/test_services.py   # one process, stop at the first failure (debugging, pdb works)
$env:BROWSER_TESTS = "1"; pytest -n 0 -s config/tests/test_modals_browser.py; Remove-Item Env:BROWSER_TESTS   # modals in Chromium
$env:BROWSER_TESTS = "1"; pytest -n 0 -s documents/tests/test_document_rows_browser.py; Remove-Item Env:BROWSER_TESTS   # document rows: titles wrap by words, badges and buttons never overlap
$env:BROWSER_TESTS = "1"; pytest -n 0 -s certificates/tests/test_signatories_browser.py; Remove-Item Env:BROWSER_TESTS   # Signatories page: names never squeezed
$env:BROWSER_TESTS = "1"; pytest -n 0 -s registrations/tests/test_checkin_browser.py; Remove-Item Env:BROWSER_TESTS   # drawing a signature, the QR check-in page at 390 px
$env:BROWSER_TESTS = "1"; pytest -n 0 -s registrations/tests/test_evaluation_photos_browser.py; Remove-Item Env:BROWSER_TESTS   # evaluation photos at 390 px, "Use in reports" at 1280 px
$env:BROWSER_TESTS = "1"; pytest -n 0 -s approvals/tests/test_approvals_browser.py; Remove-Item Env:BROWSER_TESTS   # the inbox, the Assign dialog and the general "Assign work" (every kind) at 1366 / 390 px
$env:BROWSER_TESTS = "1"; pytest -n 0 -s assistant/tests/test_chat_browser.py; Remove-Item Env:BROWSER_TESTS   # AI Assistant: keys, scrolling, fits the window, the chat box at 1366 / 390 px
$env:BROWSER_TESTS = "1"; pytest -n 0 -s reports/tests/test_generator_browser.py; Remove-Item Env:BROWSER_TESTS   # the report generator page at 1366 / 390 px
$env:BROWSER_TESTS = "1"; pytest -n 0 -s reports/tests/test_reports_page_browser.py; Remove-Item Env:BROWSER_TESTS   # the three-step Reports page (3 clicks), activity Reports tab, For payment cards (1366 / 390 px)
$env:BROWSER_TESTS = "1"; pytest -n 0 -s registrations/tests/test_part1_browser.py; Remove-Item Env:BROWSER_TESTS   # Enter key, signature choices, check-in after the window (1366 / 390 px)
$env:PDF_LAYOUT_TESTS = "1"; pytest -n 0 -s reports/tests/test_report_pdf_layout.py; Remove-Item Env:PDF_LAYOUT_TESTS   # report PDFs (+ evaluation summary, one evaluation, the generator's Activity Report / Evaluation Summary) with real WeasyPrint: nothing cut off (PDF_LAYOUT_OUT=<folder>: PDFs + PNGs)
pytest --create-db                        # rebuild the test databases: once after adding or changing migrations
$env:TEST_FAKE_NOW = "2026-10-28T23:30"; pytest; Remove-Item Env:TEST_FAKE_NOW   # whole suite at a chosen Manila time
```

## Open questions for NAVIGATU
Still unanswered (the system keeps the current rule until then; details in the ASSUMPTIONS item). One line each.
- Letterhead (469): the official Bagong Pilipinas, SOCOTEC ISO 9001 and PAB mark files, and approval to use the CSU seal and letterhead on the system's documents (until then the sample line stays on).
- Digital signatures (434): does the Supply Office accept the generated Attendance / Confirmation of Attendance with signatures given in the system?
- Participant photos (435): how long may they be kept, and is a photo release needed before photos of people go into reports?
- Draft letters (448): NAVIGATU's own Request Letter (memorandum) and Activity Design templates, and who signs "Recommending Approval" / "Approved by".
- Stamped signature (437): is the Director's stamped image (at "Noted:", PDF only) accepted, and is "Noted:" the right line?
- Privacy (394, 414, 434, 438): the final notice text, the contact person / Data Protection Officer, retention of UAT data and signatures; may scanned attendance sheets (handwriting, signatures) be sent to Gemini to be read ("Read this scan with AI", per file)?
- Certificates (177, 183, 363): the official design image, the wording, the office name and the two default signatories.
- Stand-in (344, 421, 431): who approves documents / certificates and chooses signatories when the Director is away?
- Reports (390/429, 399, 401): the official position titles for "Prepared by", calendar-year quarters, the rating interpretation scale.
- Gemini (165, 438): on the free tier Google may use the data, so a paid API key is required before real participant data (documents, scans) is read: who provides it?
