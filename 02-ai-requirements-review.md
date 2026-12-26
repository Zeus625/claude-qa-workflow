# AI draft: requirements review

Generated with [prompts/01-requirements-review.md](../../prompts/01-requirements-review.md). Not edited — see [04-my-review.md](04-my-review.md) for what I did with it.

## Unclear points

1. "Existing patient" — what happens if the user starts typing a name that doesn't exist? Can a new patient be created from this screen, or only selected?
2. "Set the duration" — free value or fixed steps? Is there a minimum and maximum?
3. "Cancel" — is the appointment deleted or does it keep a cancelled status visible in history?

## Missing acceptance criteria

- Can two appointments overlap for the same provider? If yes, is there a warning?
- Can an appointment be created in the past?
- Which time zone is used — the clinic's, the server's or the user's browser?
- Which roles can create, edit and cancel appointments? Can a provider edit another provider's schedule?
- Are recurring appointments in scope?
- Is the patient notified (reminder, email, SMS)?

## Risks

- **Wrong patient.** Two patients with the same name: the user picks the wrong one and the visit lands in the wrong record. High impact in healthcare.
- **Double booking.** Overlapping slots for one provider.
- **Time zone and daylight saving time.** An appointment shifts by an hour after a DST change.
- **Lost changes.** Editing an appointment while someone else edits the same one.

## Questions for the PO

1. Should the system allow overlapping appointments for one provider? If yes, with a warning?
2. Are appointments in the past allowed (for recording visits after the fact)?
3. Does cancel delete the appointment or set a status?
4. Which roles have access to create / edit / cancel?
5. What should the patient search show to tell apart patients with the same name (DOB, ID)?
6. Are recurring appointments and patient reminders in scope of this story?
