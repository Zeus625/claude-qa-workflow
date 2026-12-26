# My review: checking the AI draft on the real system

I checked the AI's requirements review and test cases on the public OpenEMR demo (version 8.6.0, logged in as the front desk role). This file records what the app really does, what the AI got right, what it missed, and what I added from my own experience with patient intake and notifications.

## Field names checked

| In the AI draft | In the real app |
|---|---|
| provider selector `[CHECK IN APP]` | **Provider** dropdown |
| category "Office Visit" `[CHECK IN APP]` | Exists. Default category is **Established Patient**; the **Title** field fills in automatically from the category |
| appointments section in the patient record `[CHECK IN APP]` | **Appointments** block on the patient Dashboard, with **Future Appointments** and **Recurring Appointments** |
| "patient is required" message `[CHECK IN APP]` | No text message. The **Patient** field ("Click to select") and an invalid **duration** of 0 are only outlined in red |

## Questions answered by checking the app

| Question from the AI review | What OpenEMR actually does |
|---|---|
| Overlapping appointments allowed? | Yes, with no warning |
| Appointments in the past allowed? | Yes, with no warning |
| Cancel = delete or status? | Both exist. **Delete** removes the appointment completely — from the calendar and from the patient's record. Statuses **x Canceled** and **% Canceled < 24h** cancel it but keep it |

Overlapping and past appointments are not automatically bugs: clinics double-book on purpose, and past appointments are used to record visits after the fact. The risk is that there is no warning, so a receptionist can do either by mistake. I'd raise it with the PO as a question, not file it as a defect.

## Test cases run

| Test case | Result |
|---|---|
| TC-APPT-01 Create an appointment | Passed |
| TC-APPT-02 Appointment appears in the patient's record | Passed — shown in Dashboard → Appointments → Future Appointments with the same date, time and provider |
| TC-APPT-03 Cannot save without a patient | Passed — the appointment is not saved, the form stays open and the required fields are outlined in red. No text explains the error (see findings) |
| TC-APPT-04 Two patients with the same name | Passed — two "Young, Lola" records are told apart by date of birth and ID, both in Patient Finder and in the search inside the appointment form |
| TC-APPT-05 Overlapping appointment | Saved with no warning |
| TC-APPT-07 Cancel appointment | Delete removes it with no trace in the patient record; cancel status also exists |
| TC-APPT-09 Appointment in the past | Saved with no warning |
| TC-APPT-10 Duration boundaries | Duration 0 is rejected (red outline); other values not checked |

Not run on the demo: TC-APPT-06, 08, 11, 12. The demo resets every night and is shared with other users, so I focused on what I could check reliably.

## Findings the AI draft did not predict

**1. Today's past appointments are listed under "Future Appointments" — Minor**
Reported to the OpenEMR project: [openemr/openemr#16940](https://github.com/openemr/openemr/issues/16940)
Steps: create an appointment for today at 01:00 (already past in any time zone), open the patient Dashboard.
Expected: the appointment is not listed as future.
Actual: it appears under Future Appointments. It looks like the system compares only the date, not the time. Could be by design to keep today's visits visible, but the label is misleading.

**2. "No Show" is both a category and a status**
The Category list contains **No Show**, and the Status list contains **? No show**. Because the category is not restricted, I could create a future appointment that shows as "No Show" in the patient's Future Appointments before the visit has happened.

**3. Delete leaves no trace in the patient record**
In healthcare, an appointment that disappears from the patient's history is a risk: nobody can see it existed or who removed it. Canceling through the status keeps it. I'd ask whether Delete should be limited to certain roles or replaced with a cancel status at the front desk.

**4. "Cancel" button doesn't cancel the appointment**
In the appointment form, **Cancel** only closes the form. Actual canceling is done through the Status field, and **Delete** removes the appointment. Three similar-sounding actions — easy to confuse at a busy front desk.

**5. Validation errors are shown by color only**
When Save fails, the invalid fields get a red outline but no text. Users who don't distinguish colors well, or screen reader users, get no explanation of what's wrong. This goes against the WCAG rule that color must not be the only way to convey information.

## Cases I added from my own experience

Not in the AI draft. They come from working on patient intake and patient notifications in a healthcare product.

| Case | Why it matters |
|---|---|
| **Rescheduling notifies the patient and the staff.** When an appointment is moved, the patient gets a communication with the updated visit details, and the clinic staff are notified too. | On a real project we always sent the patient a communication with the new details. A moved visit the patient doesn't know about means a missed appointment. |
| **A patient without a phone or email can't be scheduled.** | This usually happens when a patient is created manually; imports from files normally carry full data. Contact details are what let the clinic collect everything before the visit: insurance number, signed consents, consent to personal data processing, payment information. |
| **A minor needs an additional contact channel for a parent or legal guardian.** Notifications go to the minor, the guardian, or both, depending on clinic settings, and must respect confidential visits where the guardian may not be notified. | A message about a minor's visit has to reach the right person, and in some cases must not reach the parent. |
| **An inactive patient can be found, but can't be scheduled until reactivated.** | Prevents visits for patients who left the practice or whose records were merged. |
| **Scheduling a provider outside their working hours shows a warning** and suggests other times for that provider, or another provider available at that time. | Saves the front desk from booking a visit that can't happen, and keeps the patient from showing up to a closed office. |

## What I learned about the AI's draft

The AI was useful for structure: it asked the right questions about overlapping, past and canceled appointments, and its test case list covered the basics. Several of its guesses about field names were close, but it couldn't know the real ones — which is why the `[CHECK IN APP]` rule in CLAUDE.md matters.

What it missed was everything that comes from knowing how a clinic works: notifications after rescheduling, collecting patient data before the visit, guardians and confidentiality for minors. It also couldn't see usability problems like three similar buttons or errors shown only in red.

Rule added to CLAUDE.md after this review: when a requirement mentions canceling or deleting, ask whether the record must stay in history.
