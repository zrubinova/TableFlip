# TableFlip – Operating Manual

2 December 2026 · Abdourrahmane Makni

## 1. About this manual

This manual lets a team that has never seen TableFlip install it, run it, use it and check it, with no help from us. It is written for the team taking over TableFlip in week 12 (charter objective O4).

TableFlip is a local prototype of an online table booking system for one restaurant. Guests book a table through a web form. The system assigns the smallest free table that fits the party, and never gives one table to two overlapping bookings. Staff see the day's bookings and which tables are taken, and they can cancel a booking or mark it as a no-show.

| Part | Technology |
| --- | --- |
| User interface | Streamlit 1.66.1, a Python web framework that runs in the browser |
| Booking rules and table allocation | Plain Python (`tableflip/allocation.py`) |
| Storage | SQLite file database (`tableflip/data/tableflip.db`), created automatically |
| Settings | `tableflip/settings.toml` |
| Tests | Python `unittest`, 33 tests in `tableflip/tests/` |

The system runs on one computer only. It is not hosted online, and it has no real user accounts.

## 2. What you need

| Item | Requirement |
| --- | --- |
| Computer | Windows 10/11, macOS or Linux |
| Python | 3.13 or 3.14. Installation was checked on 2 December 2026 on Windows with Python 3.14.3, and on Linux with Python 3.13. Older versions are not tested. |
| Git | Any recent version, to download the code |
| Internet | Only during installation, to download Streamlit |
| Browser | Any modern browser (Chrome, Firefox, Edge, Safari) |
| Disk space | About 300 MB for the virtual environment |
| Port | 8501 free on the computer (Streamlit's default) |

To check your Python version, open a terminal and run `python --version` (Windows: `py --version`). If Python is missing, install it from [python.org](https://www.python.org/downloads/).

## 3. Installation

Installation takes about 5 minutes and is done once per computer. Run every command from a terminal (Windows: PowerShell or Command Prompt).

**Important:** the application code is on the `Developer` branch. The `main` branch only holds the planning documents, so step 2 is required.

1. Download the code:
   ```
   git clone https://github.com/zrubinova/TableFlip.git
   ```
2. Go into the folder and switch to the branch with the code:
   ```
   cd TableFlip
   git checkout Developer
   ```
3. Create a virtual environment, a private Python folder for this project:
   - Windows: `py -3.14 -m venv .venv`
   - macOS / Linux: `python3.14 -m venv .venv`
   - With Python 3.13 instead, write `3.13` in place of `3.14`.
4. Install Streamlit into it:
   - Windows: `.venv\Scripts\python.exe -m pip install -r requirements.txt`
   - macOS / Linux: `.venv/bin/python -m pip install -r requirements.txt`
5. Check the installation by running the tests (section 9).

The database does not need to be set up. It is created automatically the first time the application is opened.

**PyCharm users:** set the project interpreter to `.venv`, then make a run configuration with module `streamlit`, parameters `run tableflip/app.py`, and the repository root as working directory.

## 4. Starting and stopping

Start the application from the `TableFlip` folder:

- Windows: `.venv\Scripts\python.exe -m streamlit run tableflip/app.py`
- macOS / Linux: `.venv/bin/python -m streamlit run tableflip/app.py`

After a few seconds the terminal shows `Local URL: http://localhost:8501`, and the browser usually opens by itself. If it does not, open that address by hand. The page shows the title **TableFlip** and two tabs: **Book a table** and **Demo staff access**.

To stop the application, click in the terminal and press **Ctrl+C**. Bookings are kept in the database and are still there after the next start.

The terminal must stay open while the application runs. Closing it stops TableFlip.

## 5. Making a booking (guest, phone or walk-in)

Guests, phone bookings and walk-ins all use the same form in the **Book a table** tab. Use made-up details only.

1. Fill in **Name**, and at least one of **Phone** or **Email**.
2. Choose **Guests** (1–8), **Date**, **Start time** and **Duration** (60, 90 or 120 minutes; Default = 120).
3. Click **Book a table**.
4. A green **Booking confirmed** box shows the reference (for example `TF-3F9A…`), the table number, the date and the start–end time.

The booking rules:

- Open Tuesday to Sunday, 11:00–23:00. The stay must also end by 23:00.
- Start times are on the quarter-hour. For a walk-in, pick the current time rounded down to the quarter-hour; up to 15 minutes in the past is accepted.
- The system picks the smallest free table that seats the whole party, then the lowest table number. Tables are never combined.
- A booking ending at 20:00 and another starting at 20:00 on the same table do not overlap.

| Tables | Seats each |
| --- | --- |
| T1–T4 | 2 |
| T5–T8 | 4 |
| T9–T11 | 6 |
| T12 | 8 |

Total: 12 tables, 50 seats.

**Quick check:** in an empty database, 4 guests at 19:00 with the default duration get T5 until 21:00. A second 4-guest booking at the same time gets T6.

If no suitable table is free, a yellow message says so, and nothing is saved.

## 6. Staff tasks

Staff work in the **Demo staff access** tab. The password is `tableflip-demo`. It is a shared demonstration password, not real security.

**See the day's bookings**

1. Type the password in **Staff password** and press Enter. Without the right password, no booking data is shown.
2. Choose **Staff date** and the time in **Table availability at**.
3. The **Reservations** table lists that day's bookings in start-time order: reference, table, guests, name, phone, email, start, end and status.
4. The **Tables** table shows all 12 tables at the chosen time as Free or Taken, with the booking reference when taken.
5. Click **Refresh staff overview** to load bookings made since the page was opened. The list does not update by itself.

**Cancel a booking**

1. Choose the booking under **Reservation to update**.
2. Click **Cancel reservation**. The status becomes Cancelled and the table is free again for that time.

Cancelling is possible for a Confirmed booking until its end time.

**Mark a no-show**

1. Choose the booking under **Reservation to update**.
2. Click **Mark no-show**. The status becomes No-show and the table is free again.

The button is only active from 15 minutes after the start time. If it is greyed out, click **Refresh staff overview** to re-check the clock.

A greyed-out button shows the reason when you hover over it. Bookings are never deleted, and a Cancelled or No-show booking cannot be changed back. Actions always use the real restaurant clock (Europe/Luxembourg), not the time chosen in **Table availability at**.

## 7. Configuration

All restaurant settings are in `tableflip/settings.toml`. Stop the application, edit the file in a text editor, then start it again.

| Setting | Current value | Meaning |
| --- | --- | --- |
| `timezone` | `Europe/Luxembourg` | Restaurant clock used for all times |
| `open_days` | `[1, 2, 3, 4, 5, 6]` | Open days; Monday = 0, Sunday = 6 (closed on Mondays) |
| `opening_time` / `closing_time` | `11:00` / `23:00` | A stay must start and end inside these hours |
| `start_interval_minutes` | `15` | Start times on the quarter-hour |
| `past_tolerance_minutes` | `15` | How far in the past a walk-in may start |
| `allowed_durations` | `[60, 90, 120]` | Stay lengths offered, in minutes |
| `default_duration` | `120` | Used when the guest picks Default |
| `maximum_party_size` | `8` | Largest party for one booking |
| `staff_password` | `tableflip-demo` | Demo password for the staff tab |
| `[tables]` | T1 = 2 … T12 = 8 | Table names and seats each |

Do not change the tables while a database with bookings exists. Existing bookings would then point at tables that no longer match. To change the layout, reset the database first (section 8).

The form's labels still say 11:00–23:00 and groups of 1–8 even if these settings change, because that text is written directly in `app.py`.

Raising `maximum_party_size` above 8 has no effect: the Guests field in `app.py` and the database both stop at 8.

## 8. Data, backup and reset

All bookings are stored in one file: `tableflip/data/tableflip.db`. It is created the first time the page is opened, it is kept between restarts, and Git ignores it, so it is never uploaded to GitHub.

- **Backup:** stop the application, then copy `tableflip.db` somewhere safe.
- **Restore:** stop the application, then put the copy back in `tableflip/data/`.
- **Reset (start with no bookings):** stop the application and delete `tableflip.db`. A new, empty database is created at the next start. This cannot be undone without a backup.

The database holds guests' names, phone numbers and emails. Use made-up data only. The prototype has no encryption or real login.

## 9. Running the tests

The 33 automated tests check the booking rules, table allocation, overlap boundaries, saving, staff actions and two bookings arriving at the same moment. They take about 5 seconds and use temporary databases, so your real bookings are never touched.

From the `TableFlip` folder:

- Windows: `.venv\Scripts\python.exe -B -m unittest discover -s tableflip/tests -v`
- macOS / Linux: `.venv/bin/python -B -m unittest discover -s tableflip/tests -v`

A fully passing run ends with `Ran 33 tests` and `OK`. A warning about `ScriptRunContext` may appear. It is harmless.

**Current status (2 December 2026):** on the latest `Developer` commit, 32 of the 33 tests pass. The failing test is `test_no_data_or_queries_until_correct_password`. It still looks for the old tab name "Demo access - not secure", but the last UI update renamed the tab to "Demo staff access". The application works; only the test is out of date. It is listed as a known issue in section 11.

## 10. Troubleshooting

| What you see | Cause | What to do |
| --- | --- | --- |
| No `tableflip` folder or `requirements.txt` after cloning | You are on the `main` branch | Run `git checkout Developer` |
| `No module named streamlit` | Started with the system Python, not the `.venv` one | Use the exact start command from section 4 |
| `py -3.14` or `python3.14` not found | That Python version is not installed | Install it, or use 3.13 in its place |
| `Port 8501 is already in use` | TableFlip or another Streamlit app is already running | Close the other terminal, or add `--server.port 8502` to the start command |
| "Booking unavailable, please try again later or call the restaurant" | The database could not be opened or written | Check that `tableflip/data/` exists and is not read-only; restart; restore a backup if needed |
| "Sorry, we have no free table for …" | Every suitable table is taken at that time | Normal result; try another time |
| "The restaurant is closed on Mondays." | Date is a Monday | Choose Tuesday–Sunday |
| "Your stay must start and end between 11:00 and 23:00." | Start + duration ends after 23:00 | Start earlier or choose a shorter duration |
| "The start time is more than 15 minutes in the past." | Date or time already passed | Choose a later time |
| "Incorrect demo password." | Wrong staff password | Type `tableflip-demo` |
| **Mark no-show** stays greyed out | Less than 15 minutes since the start, or the page is stale | Wait, then click **Refresh staff overview** |
| A new booking is missing in the staff view | The staff view does not update by itself | Click **Refresh staff overview** |

## 11. Known limitations and open issues

Known issues in this version. They are not fixed, but none of them stops the system from working:

- **One automated test is out of date.** `test_no_data_or_queries_until_correct_password` (`tableflip/tests/test_staff.py`, line 167) still expects the old staff tab name "Demo access - not secure". The app now shows "Demo staff access", so 32 of 33 tests pass. To fix it, change the text on line 167 to "Demo staff access".
- **`README.md` still uses the old tab name** "Demo access - not secure". The screen says "Demo staff access".
- **The code is only on the `Developer` branch.** The `main` branch holds only the planning documents (see section 3).

Limits of the prototype, by design:

- Runs on one computer only; no hosting and no access from other devices.
- The staff password is plain text in `settings.toml`. It is not real security.
- The staff view needs a manual refresh to show new bookings.
- Guests cannot cancel their own booking; staff cancel it for them.
- Bookings cannot be edited. To change one, cancel it and book again.
- No outage mode: taking bookings while the system is down (business requirement 10) was moved out of scope in the charter.
- Out of scope per the charter: payments, menu, combining tables, waiting list, SMS/email, several restaurants, POS integration.

## 12. Checking that it works

After installing, do these checks to confirm the system works as described. Tick each step as it passes.

- [ ] Clone the repository and check out `Developer` (section 3).
- [ ] Create `.venv` and install the requirements (section 3).
- [ ] Run the tests: 32 of 33 pass. The one failure is the known out-of-date test (sections 9 and 11).
- [ ] Start the application and open `http://localhost:8501` (section 4).
- [ ] Book 4 guests at 19:00 on a future Tuesday–Sunday: confirmed on T5 until 21:00 (section 5).
- [ ] Book another 4 guests at the same time: confirmed on T6.
- [ ] Stop and restart the application: both bookings are still in the staff view (section 6).
- [ ] Cancel the T6 booking: status Cancelled, T6 Free at 19:00.
- [ ] The Guests field stops at 8, and a Monday booking is refused with "The restaurant is closed on Mondays."

If a step fails, look it up in the troubleshooting table (section 10). If it is not there, contact the TableFlip team below.

**Contacts (TableFlip team):** Abdourrahmane Makni and Dylan Almeida (developers), Eman Abdai (QA), Zuzana Rubinova (business analyst), Illia Nykytiak (project manager). Code: [github.com/zrubinova/TableFlip](https://github.com/zrubinova/TableFlip), branch `Developer`.
