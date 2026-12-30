# Spark ERP · College administration

The prototype shows how a college can organize academic records and administrative work around different users. Students need access to their own information, faculty work with classes and assessments, and administrators track applications and unresolved actions.

## From application to fee follow-up

1. An admissions officer enters a fictional application. The admissions store gives the record a pending status and includes it in the verification workload.
2. The officer uses verification, eligibility, merit and seat allocation screens to review the applicant. The application detail view gives staff a place to inspect an individual case.
3. The dashboard derives its counts from application records. An approved, confirmed or interview-stage application with unpaid fees can appear in the fee follow-up count.

## Why two dashboard totals can differ

Verification and fee follow-up answer different questions. An applicant leaving verification may still need to pay. Counting applications by status and payment flag lets staff identify the next action without maintaining a second set of totals.

## Suggested demo

Record the verification count, create a sample application and check the change. Reload the page to inspect persistence. Open a different role on the same browser origin to compare views, then use a different port to demonstrate storage isolation.

## Scope and limitations

The prototype uses local browser state. Role-specific screens demonstrate the experience. Shared institutional records, server-enforced permissions and concurrent edits need a backend before real student data can be used.

## Explore the implementation

- [Admissions state and counts](src/store/admissionsStore.js)
- [Shared records](src/store/erpStore.js)
- [Portal navigation](src/App.jsx)

[Return to the README](README.md)
