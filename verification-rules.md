# How I check AI output

AI is fast and confident. Being confident is not the same as being right. These are the checks I run before trusting anything it produces.

## Test cases

- [ ] Every UI element and field name exists in the real app (AI likes to invent them)
- [ ] Each case checks one thing
- [ ] Expected results are specific ("error 'Date is required' under the field"), not vague ("system shows an error")
- [ ] Negative and permission cases are there, not only the happy path
- [ ] Cases from product knowledge are added: where it broke before, what users complain about

## Bug reports

- [ ] I reproduced it again following the written steps exactly
- [ ] Environment, build and user role are correct
- [ ] Actual result is what I saw, not what AI guessed
- [ ] Severity is set by me

## Log analysis

- [ ] The error AI points to really is the first one in time, not just the loudest
- [ ] I confirmed the cause another way (reproduced, checked the data, asked the developer)

## SQL

- [ ] Table and column names are real
- [ ] I ran it and the row count makes sense
- [ ] It's read-only on shared environments

## Automation code

- [ ] It runs
- [ ] It fails when the checked condition is broken
- [ ] Locators are stable (roles and labels, not generated classes)
- [ ] No hard-coded waits

## What stays human

These I don't hand to AI at all:

- **Exploratory testing.** Noticing that something is "off" comes from experience with the product.
- **Accessibility.** I test with the NVDA screen reader and keyboard only. AI can't hear how a screen reader announces a form.
- **SSO, social logins, captchas, two-factor flows.** They need real accounts and a person.
- **Real mobile devices.** Gestures, notifications, poor network, interruptions.
- **Language and tone.** In Ukrainian, AI often produces calques from Russian or a tone that's too formal. A native speaker catches it in one read.
- **Usability.** Whether a flow makes sense to a tired nurse at the end of a shift is not something a model can judge.
