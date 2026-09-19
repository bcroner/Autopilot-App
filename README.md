# Autopilot app

A guided, six-step web app that walks an entrepreneur through a disciplined method:
find a real problem, prove it, build it, and price it fairly. Django API (`backend/`) and Angular UI (`frontend/`).

| Step | What the person does | What the app enforces |
|---|---|---|
| 1. Observe | Writes a Need Brief and adds evidence | At least one **revealed** signal (something people did) before anything can be tested |
| 2. Record what you conceived | Describes the idea in their own words | Entries are timestamped and **can never be edited or deleted**; each records whether AI helped |
| 3. Test | Designs a probe and locks it | "If right" and "if wrong" must differ; the kill line can't be above the promote line; the rules are fingerprinted (SHA-256) at lock and **cannot be edited afterward** |
| 4. Let the evidence decide | Records results | The locked rules decide the outcome; tampering with them in the database voids the test; overrides need a written reason |
| 5. Build | Writes a Charter and tasks | **Nothing can be built before a PROMOTE**; every task needs acceptance commands; tasks download as files for an overnight build harness |
| 6. Price fairly | Publishes prices and records sales | **One price per customer class**; any sale that differs from its published price is flagged |

The rules are enforced in the API, not just the screens, so calling the API
directly can't skip a step.

---

## Run it locally

Requires Python 3.12+, Django 5, and Node 20+.

```bash
cd backend
python manage.py migrate
python manage.py runserver 127.0.0.1:8000
```

In a second terminal:

```bash
cd frontend
npm install
npx ng serve
```

Open http://localhost:4200. The Angular dev server forwards `/api` to Django.

Run the tests:

```bash
cd backend
python manage.py test ventures
```

---

## Security: local use only, for now

This is a single-user tool meant to run on your own machine.

- **There is no login.** Anyone who can reach the server can read and change
  everything. Don't expose it to the internet.
- **Task files contain shell commands** (the acceptance checks) that the overnight
  harness will run. Only run task files you wrote or have read.
- `DEBUG` defaults to on for local development, which also generates a throwaway
  secret key. Before any shared or public deployment, set `DJANGO_DEBUG=0` and a real
  `DJANGO_SECRET_KEY` (the app refuses to start in production without one), add
  authentication, and configure `ALLOWED_HOSTS`.
- CSRF protection is on: Django issues an `XSRF-TOKEN` cookie that Angular sends
  back automatically.

## Not legal advice

Step 2's record helps show who conceived an idea, but it doesn't make anyone an
inventor, and nothing here files or prepares patent applications. Talk to a
registered patent practitioner before filing.

## What's not built yet

- Accounts, and sharing a venture between people
- Running a build harness from the browser (tasks are downloaded as files for now;
  the harness itself isn't part of this repository)
- Showing Morning Briefs and Judge verdicts in the app

---

## License

Free for noncommercial use under the [PolyForm Noncommercial License 1.0.0](LICENSE).
Commercial use, including running it for a business, requires a license from RZN AI.
See [LICENSING.md](LICENSING.md).

Related: [Open Buildouts](https://github.com/bcroner/Open-Buildouts), opt-in paid work
with a Contributor Bill of Rights.
