# Microsoft 365 and Kipu lifecycle automation lab

Status: The form-to-tracker prototype was tested. The separate lifecycle draft is inactive, incomplete and untested; do not run or enable it. It was suspended because the owner lacks Power Automate Premium.

## Current lifecycle draft

Intended sequence: HR submits a form request, HR approves, IT approves, and automation onboards or offboards the person. IT receives a success or failure notification. For now, offboarding should notify IT to remove licenses manually because Premium is unavailable.

The draft combines form intake and approval gates with an onboarding/offboarding switch. It has failed placeholders and untested account-action scaffolds, not a working lifecycle automation. The draft has no runs.

The onboarding scaffold maps profile information and a candidate username, but collision validation, safe credential handling and Business Standard assignment remain incomplete. Offboarding has refresh-token and sign-in-block scaffolds after failed stops. The manual license-removal notification is being drafted but is not configured, saved or tested. Identity validation and outcome notification remain incomplete. No accounts were changed by this draft.

The saved license-details GET requires Premium; its removal is staged in the designer but not yet saved. The earlier manual-flow and prototype descriptions below are historical.

The shared synthetic form feeds the draft and includes optional lab job title and offboarding account UPN fields. It is not for real requests.

## Goal
Explore role-based onboarding and offboarding for Microsoft 365, Kipu EMR and Kipu Compliance using a Microsoft 365 trial lab.

## Earlier proposed flow (historical)
1. HR enters and confirms a manual request; IT reviews it.
2. Map the role to required access and approvals.
3. IT carries out and verifies onboarding or offboarding in a test scope.
4. Use a supported Kipu integration if available; otherwise use a tracked manual step.
5. IT confirms completion on the tracking sheet and records the outcome.

## Earlier lab form prototype (historical)

At this earlier stage, the synthetic Forms prototype collected request type, first and last name, phone number, job description and primary job location. It was not connected to provisioning.

A Power Automate flow retrieves each form response and adds it to the lab Excel tracker. One synthetic Joiner test ran successfully; the tracker row contained the submitted fields. HR confirmation and IT completion fields remained blank. A synthetic Leaver test with only required fields also ran successfully; the tracker contained the request and left optional, HR confirmation, and IT completion fields blank.

The synthetic form now requires an HR confirmation choice: Confirmed or Not confirmed. It is restricted to a designated HR lab responder; no invitation has been sent. A test submitted by the form owner, temporarily allowed to respond for testing, produced a successful run and a tracker row with Confirmed. This is not an HR approval.

A second owner-submitted synthetic Leaver test selected Not confirmed. The run succeeded and the tracker recorded Not confirmed; optional, HR confirmed-by/date, and IT fields remained blank. This verifies logging only, not a gate or an actual HR approval.

The flow is configured to log either choice; it does not gate or route unconfirmed requests. HR confirmed-by/date and IT completion are not populated automatically. A test submission made while the flow was off did not appear in the tracker; replay and failure handling are not configured.

The tracker supports the planned manual handoff. Approval, notification, account provisioning and Kipu integration are not configured. No real user accounts were changed.

## Discovery
- The trial reports Entra ID Free. Lifecycle Workflows returned a 401 access error; the cause is not confirmed.
- Lifecycle Workflows require appropriate Entra ID Governance licensing and an authorized role.
- Kipu EMR offers federated sign-in by request. SSO alone does not establish automatic provisioning.
- Kipu EMR and Kipu Compliance provisioning capabilities remain to be verified with the vendor.

## Inputs to define
- Specific lab approver accounts, approval order and effective dates.
- Role-to-group, license and application access matrix.
- Timing, exceptions, retention and recovery.
- Kipu-supported interfaces and responsibility for manual steps.
- Review any additional screenshots to exclude private tenant data.

## Lab validation
Use synthetic test data only. Keep provisioning workflows disabled until their scope and steps are reviewed. Test end-to-end joiner and leaver handling, failure handling, and verification before considering production.


## Screenshot

Lifecycle Workflows returned an access error in the trial. The cause is not yet confirmed.

![Cropped Lifecycle Workflows access error](lifecycle-workflows-access-error.png)


## Readiness-label test

The lab flow sets IT status to "Ready for IT review" when the HR confirmation choice is Confirmed, and to "Not ready - HR not confirmed" otherwise. This is a tracker label, not an approval, notification, provisioning action, or enforcement gate.

Automated replays of the synthetic Confirmed Joiner and Not confirmed Leaver responses both succeeded and produced the corresponding labels in the tracker. Replaying created duplicate rows for the same response IDs; duplicate prevention and recovery are not configured. These tests were not new HR decisions.

![Successful synthetic confirmed-path flow run](confirmed-readiness-flow.png)
## Manual IT completion simulation

A tracker owner manually updated a replayed Confirmed synthetic row with "Simulation complete - no action", "Simulated - no provisioning", a synthetic IT label, and a test date. This replaced the readiness label on that duplicate row. It demonstrates data entry only: it was not an actual IT approval or provisioning action, and the sheet does not enforce HR confirmation or verify the person entering completion. Duplicate prevention and recovery remain unconfigured.

![Synthetic manual IT completion](synthetic-it-completion.png)

## Synthetic reconciliation and manual recovery

Forms showed five synthetic responses. Comparing response IDs with the tracker revealed one submission made while the flow was Off was missing, while two replayed IDs had duplicate rows. The owner manually copied the missing test response using its original ID and matching fields, and marked the IT status "Manually recovered - synthetic, no action". HR confirmed-by/date and IT completion remained blank. This was not a new HR decision, an automated replay, or account provisioning.

Existing duplicate rows remain; the flow has no automatic deduplication or recovery for missed submissions. Reconciliation here was a manual synthetic exercise, not a production recovery method.

![Synthetic reconciliation and manual recovery](synthetic-reconciliation.png)


## Duplicate-prevention experiment

The synthetic form now uses Onboarding and Offboarding for its title and request choices. An owner-submitted synthetic Onboarding request produced a row in a separate experiment tracker. This was not an HR approval or an account action.

A copied flow attempted to compare the response ID with existing tracker rows before adding a row. Replaying the same synthetic response reported a successful run but added a second row for ID 6. The attempted check did not prevent this duplicate; the cause remains under investigation. The experiment is off, and it is not a production deduplication or recovery mechanism. The original synthetic form-to-tracker flow remains on.

![Duplicate rows after synthetic replay](dedup-replay-duplicate.png)


Follow-up: the Forms trigger response ID was numeric while the Excel row ID was text. The experiment now converts the trigger ID to text before comparing it. Replaying the same synthetic response again returned Test succeeded: Duplicate found was true and Add row was skipped. The experiment tracker still contained the two earlier ID 6 rows and no third row. This is one sequential replay, not removal of existing duplicates or proof of reliable deduplication under concurrency, pagination, or new-response cases. The experiment remained Off; the original flow was unchanged.

![Synthetic duplicate-found branch skipping the add-row action](dedup-replay-skipped.png)


A new owner-submitted synthetic Offboarding request with Not confirmed was tested in the isolated experiment. The run succeeded and added one new ID 7 row labeled Not ready - HR not confirmed. This was not an HR decision or an account action. The experiment was returned Off; the original synthetic flow remained On. This single unique-response test and the prior sequential replay do not prove concurrency safety, pagination coverage, or recovery. The two existing duplicate ID 6 rows remain.

![Unique synthetic response in the experiment tracker](dedup-unique-response.png)

After enabling trigger concurrency control (degree 1, maximum waiting runs 10) and Excel List rows pagination (threshold 5,000) in the isolated experiment, a replay of synthetic response ID 7 succeeded. Duplicate found was true, Add a row was skipped, and the refreshed experiment tracker still contained one ID 7 row. The earlier duplicate ID 6 rows remain. This is one sequential replay, not a test of concurrent submissions, cross-flow writes, coverage beyond the threshold, atomic uniqueness, or recovery. The designer warns that trigger concurrency control cannot be turned off once enabled. The experiment remains Off; the original synthetic flow was not changed.


## Storage-layer uniqueness experiment

A separate synthetic Microsoft List has a required single-line response key with unique values enforced. In a manual UI test, the first synthetic key was accepted and a second item with the same key was rejected; one item remained.

![Manual synthetic duplicate rejection](list-duplicate-rejected.png)

The manual UI test was a storage-only test; at that point no form or flow was connected. Concurrent writes, flow error handling, retries, reconciliation, and recovery had not been tested. The result did not establish end-to-end idempotency or production readiness; the original Excel prototype remained unchanged.

A separate manually triggered Power Automate flow used SharePoint Create item against the synthetic list. A new synthetic key was accepted (HTTP 201). Resubmitting the same run failed with BadRequest: duplicate values were found in Response key. The refreshed list showed one item for that key. This is one sequential replay, not a concurrency, retry, recovery, or end-to-end Forms test. The flow does not handle duplicate errors; the original form-to-tracker flow was not changed.

![Synthetic list flow duplicate replay rejected](list-flow-duplicate-rejected.png)


A separate manually triggered copy used two parallel SharePoint Create item branches against the same synthetic List and submitted the same fresh synthetic key to both. One branch succeeded with HTTP 201; the other failed with BadRequest stating the Response key was a duplicate, so the overall run failed. The List showed one item for that key.

This is one parallel-branch experiment; the displayed run durations do not prove that the writes arrived simultaneously at storage. It is not a load, retry, error-handling, recovery, or end-to-end Forms test and does not establish production readiness. The isolated copy was returned to Off; the original form-to-tracker flow was not changed.
## Synthetic list write failure triage

A separate manually triggered lab copy adds a review path after the synthetic List Create item action fails or times out. Compose instructs the operator to review the run and list state before retrying rather than assuming a duplicate; a Failed Terminate follows it so the failure is not masked.

With an existing synthetic key, Create item failed with a duplicate Response key error, Compose and Terminate succeeded, and the overall run remained Failed. With a fresh synthetic key, Create item succeeded, Compose and Terminate were skipped, and the refreshed list showed one item for that key.

![Synthetic triage success path](synthetic-triage-success.png)

These tests cover one duplicate failure and one fresh write only; timeout and other failure causes were not tested. The experiment does not automatically retry or provision accounts. The isolated triage copy was returned to Off, and the original form-to-tracker flow was not changed.
## Form-to-List receipt experiment

An isolated copy of the lab form flow retrieves the synthetic response and creates a receipt in the unique-key List using the Forms response ID. It does not write to the Excel tracker or perform downstream processing. The copy was enabled only for the test and returned to Off.

A synthetic form submission produced a successful run and one List receipt. A sequential resubmission of that run failed at Create item with a duplicate response-key BadRequest; the List still contained one receipt for that response. The replay is not handled as a successful no-op.

This is a receipt-only experiment, not an end-to-end idempotency or recovery solution. It is not integrated into the original form-to-Excel flow. Concurrent deliveries, non-duplicate failures, retries, reconciliation and downstream completion were not established by this test.
## Synthetic atomic request tracker experiment


A separate lab List stores a required, unique Forms response key together with request type, first name and last name in one Create item. An isolated copy of the form flow was retargeted to this List; the original Excel tracker flow was not changed.

One synthetic onboarding submission succeeded with HTTP 201. A sequential resubmission of that run failed at Create item with a duplicate Response key BadRequest. The refreshed All Items view showed one row for that response, with the submitted synthetic fields. The replay is not handled as a successful no-op.

This test covers one initial write and one sequential replay only. It does not establish concurrent delivery behavior, failure recovery, downstream completion, approvals or account provisioning. The isolated flow was enabled for the test and returned to Off.


## Onboarding requirements under design

HR enters the request information; HR approval comes first, followed by IT approval. The existing form and tracker do not implement these approval gates.

Each onboarding request needs a Microsoft 365 business license, not an administrative role. The exact plan, availability and assignment process remain to be determined.

The intended email local part is lowercase first initial plus full surname. For a collision, the example uses the second person's full first name and surname: Alex Smith gets asmith first; Ava Smith would get avasmith. Separator and further collision handling are not yet specified. An existing account must not be overwritten.

These are design requirements only. Approvals, address checks, account creation and licensing are not automated; named lab approvers and failure handling remain open.
