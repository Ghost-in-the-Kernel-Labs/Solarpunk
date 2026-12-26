# Solarpunk

> **Archived, 2026-12-26 (SP-057).** Solarpunk was built as a working demonstration for a role at a solar operator;
> the role went elsewhere, and the project now stands as a finished portfolio piece. Nothing more is planned. Start
> with [DEMO.md](DEMO.md)'s "The ISO walk": one ISO 55001 requirement walked from its clause to a timed failed check,
> the fault it raised, a named engineer's ticket refused closure without a root cause and again without proof, and the
> same check passing after the fix, every link a stored record. How it was built and checked is in
> [docs/journal/](docs/journal/INDEX.md) (J-141 to J-160 for the walk, with its three independent dry runs) and the
> decisions in [theGhost.md](theGhost.md).

A quality harness for utility-scale solar operations and maintenance: synthetic SCADA telemetry, a KPI engine (availability, performance ratio, energy yield, MTBF/MTTR) whose every number has a hand-checkable example, a CMMS-style work-order ledger with root-cause codes, and a clause register tracing each ISO 9001 and ISO 55000 requirement to the test that holds it.

Solarpunk models a solar site the way its operator sees it: a fleet of assets (the site, inverters, strings,
trackers, meters, sensors), a closed catalogue of fault codes and a ledger of when each fault opened and closed,
five-minute telemetry, and remote tests run against each asset's data feed on a schedule. Each asset wears a colour:
green when its last run passed, yellow when a remote test failed, red while it carries an open outage.

It is written in Python's standard library alone, with a native tkinter window on Windows and Linux, and nothing
installed for the product itself. The tests are the audit: every KPI has a worked example in its contract held as a
golden, the first four (SOL-07 to SOL-10) are also recomputed by a blind mirror written by an agent that never saw the
code, every product line was mutation-tested nightly until the archive (SP-012, paused 2026-12-26), and `scripts/clauses.py` reports which ISO clause each test holds.

## Commands

    python3 -m solarpunk.ui --demo      # the demo: rebuilds its store in a temporary folder and opens the fleet window (DEMO.md)
    python3 -m solarpunk.cli test run   # every remote test over every asset of solarpunk.db, once (--db for another)
    python3 -m solarpunk.cli test list  # the remote tests, each with its asset kinds and clauses
    python3 -m solarpunk.cli test add tracker_moving --clause 55000-9.1   # scaffold a new remote test
    python3 -m solarpunk.cli report OAHE 2026-06-01T00:00:00+00:00 2026-06-02T00:00:00+00:00 --csv   # power output
    python3 -m solarpunk.cli field load PATH --db field.db   # public PV telemetry from a local copy (docs/FIELD-DATA.md)
    python3 -m solarpunk.cli field baseline --from 2023-02-01 --to 2023-04-30 --db field.db   # alarms a day at a time
    bash scripts/fast.sh                # the fast loop: every document check and unit test, nothing installed
    python3 -I scripts/clauses.py       # the clause report: each ISO 9001 and ISO 55000 clause and its test

On Windows the repository's `solarpunk.cmd` makes it one word, typed in the `Solarpunk` folder (or anywhere, with that
folder on PATH): `solarpunk` opens the window, `solarpunk --demo` the demo, `solarpunk test run --db <the path the demo printed>` runs the
remote tests, `solarpunk test list` and `solarpunk test add <name> --clause <id>` as above, `solarpunk report <site>
<start> <end>` the power-output report; the clause report is `solarpunk clauses`, and `solarpunk --help` lists every
command. `solarpunk --shortcut`, typed in the folder that holds your store, puts a Solarpunk shortcut wearing her icon on
the desktop. A store that holds accounts opens on a sign-in, and a command that acts takes `--as EMAIL` and asks
for its password, and every act is then that account's: an engineer acts as themself, an operator names the engineer
whose word it is (`--for ENGINEER`; "On the word of" in the window); a store with none opens as before. `solarpunk account init`, typed on the machine, makes the first
admin, once; an admin then runs `solarpunk account add|reset|deactivate --as EMAIL`, and `solarpunk account list` lists
them (an account is stopped, never deleted). In the window, "Manage tests" lists the test scripts (a new test is a new Python script in
`solarpunk/remote/tests/`, and the window's New test writes one to fill in), and "Reports" opens the same report with the site's power curve. `DEMO.md` has the setup, the click
order and the talk track. `scripts/save.sh` saves a session's work on its own branch, `scripts/gate.sh --fast` is the
check before a landing, `scripts/commit.sh -a -F <message> --ship` lands it and pushes `main` in one step, `main`
moving only once origin takes it (SP-014), and the full `scripts/gate.sh` runs at each tune-up (C-040).

## The roadmap

- Phase 0, founding: done.
- Phase 1, the fleet, its faults, its numbers (the registry, the ledger, telemetry, the KPI engine): done.
- Phase 2, the feed, the remote tests, the clock (simulator, receiver, scheduler, mailer, the scheduled run): done.
- Phase 3, the native front end (the fleet, asset and add-asset windows, the demo): done.
- Phase 4, the work-order ledger: done.
- Phase 5, one word to run it (`solarpunk`, `solarpunk --help`, the `test` commands): done.
- Phase 6, reports and diagnostics (the power-output report, four inverter diagnostics, their windows): done.
- Phase 7, faults suggested by tests, assigned by engineers (and the gate hardened): done; reopened by
  SP-046 (faults from telemetry, a written root cause, a ticket from a failed test) and closed again by Tune-up commit 7.
- Phase 8, local tickets (status flow, priorities, response targets, the ticket ledger): done (SP-022).
- Phase 9, the fleet window as an operations root (headings, causes, the icon, Manage tests): done (SP-023,
  SP-030).
- Phase 10, runs per asset (a Runs button, each run, runs by test, power, error counts, graphed): done (SP-024).
- Phase 11, tickets in the windows (the adapter, the local tracker, a Tickets window): done (SP-022, SP-023).
- Phase 12, accounts and authentication (every act attributed to a signed-in account): in progress, every item done but 12.7, which waits (SP-036; Tune-up pass 12, J-104).
- Phase 13, the tests and their record (what a test is, suites, a Tests window): in progress, 13.1 to 13.7, 13.12 and 13.13 done
  (SP-016, SP-019, SP-020, SP-047, SP-049; J-115, J-116, J-126, J-127, J-129, J-130).
- Phase 14, the ISO traceability matrix (clause, control, evidence per site and period; evidence that cannot be deleted): not started (SP-044).
- Phase 15, quality management (inspection checklists and evidence, CAPA effectiveness, document control): not started
  (SP-029; was Phase 18, SP-044).
- Phase 16, condition and maintenance planning (baselines, preventive schedules, condition-based work): not started
  (SP-029).
- Phase 17, anomaly detection and alarm correlation: not started (SP-029).
- Phase 18, contractor performance management: not started (SP-029; was Phase 19, SP-044).
- Phase 19, multiple inverter vendors (vendor profiles, normalized and simulated): not started (SP-029; was Phase 20, SP-044).
- Phase 20, Azure (the deployment guide, Key Vault, Blob Storage, Azure Monitor; standard library only): not started (SP-037; was Phase 21, SP-044).
- Phase 21, the network's security (the feed, the receiver, company sign-in, and the central server's design): not started (was Phase 14, SP-044).
- Phase 22, the network (a central server with many clients, planned from Phase 21's decisions): not started (was Phase 15, SP-044).

`docs/ROADMAP.md` holds the plan, `TODO.md` the open items in order, `docs/DONE.md` what is finished;
`test/test_readme.py` holds each line above to those two files.

## Where to read next

An agent starts at `CLAUDE.md`. Where the product is going, in Ghost's words, is `docs/GOAL.md`. The numbers, their invariants and their hand-checkable examples are in
`docs/CONTRACT.md`.
