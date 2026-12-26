# AI draft: test cases

Generated with [prompts/02-test-cases.md](../../prompts/02-test-cases.md). Not edited — see [04-my-review.md](04-my-review.md).

## High

**TC-APPT-01 — Create an appointment for an existing patient**
Preconditions: logged in as front desk user; patient "Test Patient A" exists.
1. Open the calendar.
2. Select provider [CHECK IN APP], today's date, a free slot at 10:00.
3. In the patient field search "Test Patient A" and select them.
4. Select category "Office Visit" [CHECK IN APP], duration 15 minutes.
5. Save.
Expected: the appointment appears in the provider's calendar at 10:00–10:15 with the patient's name.

**TC-APPT-02 — Appointment appears in the patient's record**
Preconditions: TC-APPT-01 done.
1. Open the patient's record.
2. Open the appointments section [CHECK IN APP].
Expected: the appointment is listed with the same date, time, provider and category.

**TC-APPT-03 — Cannot save without a patient**
1. Open the new appointment form.
2. Fill provider, date, time, category. Leave patient empty.
3. Save.
Expected: the appointment is not saved; the user sees a message that a patient is required [CHECK IN APP].

**TC-APPT-04 — Two patients with the same name are distinguishable**
Preconditions: two patients "Test Twin" with different dates of birth.
1. In the patient search type "Test Twin".
Expected: both appear in the results with information that tells them apart (DOB and/or ID).

**TC-APPT-05 — Overlapping appointment for the same provider**
Preconditions: provider has an appointment 10:00–10:30.
1. Create another appointment for the same provider at 10:15.
Expected: [CHECK WITH PO] — either blocked or saved with a warning.

## Medium

**TC-APPT-06 — Edit appointment time**
1. Open an existing appointment, change time from 10:00 to 11:00, save.
Expected: the appointment moves to 11:00 in the calendar; nothing remains at 10:00.

**TC-APPT-07 — Cancel appointment**
1. Open an existing appointment, cancel it.
Expected: [CHECK WITH PO] — removed from the calendar or shown with a cancelled status.

**TC-APPT-08 — Double click on Save**
1. Fill a valid appointment, double-click Save quickly.
Expected: exactly one appointment is created.

**TC-APPT-09 — Appointment in the past**
1. Create an appointment for yesterday.
Expected: [CHECK WITH PO].

**TC-APPT-10 — Duration boundaries**
1. Try duration 0, 1, and the maximum value the field allows, and maximum + 1.
Expected: 0 is rejected; 1 and maximum are saved; maximum + 1 is rejected or capped.

## Low

**TC-APPT-11 — Appointment across midnight**
1. Create an appointment at 23:45 with 30 minutes duration.
Expected: shown correctly on both days or blocked with a clear message.

**TC-APPT-12 — Appointment on a daylight saving time change day**
1. Create an appointment at 09:00 on the day clocks change.
Expected: shown at 09:00 local time, before and after the change.

## Not covered from the information given

- Recurring appointments
- Patient reminders and notifications
- Role permissions (need the role matrix)
- Concurrent editing by two users
