Microsoft 365 and Kipu lifecycle automation lab

I’m using a Microsoft 365 trial tenant to test how HR and IT could handle onboarding and offboarding for Microsoft 365, Kipu EMR, and Kipu Compliance. I’ve tested request tracking, duplicate handling, and a simulated IT handoff. All the requests were synthetic.

## Where the lifecycle draft stands

**The lifecycle draft is Off and has never run. Leave it Off.** I paused it because the saved license-details lookup requires Power Automate Premium. I removed the step in the designer, but the change is still unsaved.

The flow I’m working toward starts with a form submission, then goes to HR for approval and IT for approval. After both approve, it would take the onboarding or offboarding path and report the result to IT. For now, the offboarding plan is to have IT remove licenses manually.

I started mapping profile details and the proposed username. I still need to check for username collisions, decide how to handle initial credentials, and confirm Business Standard availability and assignment. The offboarding draft has untested steps for blocking sign-in and revoking sessions, plus failed placeholders. I still need to verify the target account and finish the notifications. The manual license-removal notification is unsaved and untested. The draft hasn’t changed any accounts.

## Getting requests into Excel

I tested both onboarding and offboarding submissions. Optional fields stayed blank when I left them empty. I also tried both HR confirmation choices myself. Confirmed set the status to “Ready for IT review.” Not confirmed set it to “Not ready - HR not confirmed.” Both answers create a tracker row, and the labels only reflect the form choice. The designated HR lab responder hasn’t been invited yet.

![Confirmed test run. The condition set the readiness value, and the flow added a row to Excel.](screenshots/confirmed-readiness-flow.png)

*Confirmed test run. The condition set the readiness value, and the flow added a row to Excel.*

I marked a replayed row “Simulation complete - no action” to see what a completed IT entry would look like. I entered the status and date by hand. No account action took place.

![The tracker shows the status and completion details I entered for the IT simulation.](screenshots/synthetic-it-completion.png)

*The tracker shows the status and completion details I entered for the IT simulation.*

When I compared five Forms responses with Excel, I found one missing response and two response IDs with duplicate rows. I had submitted the missing response while the flow was Off. I copied it into Excel with the original ID and marked it “Manually recovered - synthetic, no action.” The original flow still has no automatic recovery.

![I added response ID 3 back by hand. The replayed IDs still appear twice.](screenshots/synthetic-reconciliation.png)

*I added response ID 3 back by hand. The replayed IDs still appear twice.*

## Testing duplicates in an Excel copy

My first duplicate check still let a replay add a second row for ID 6. Forms returned the ID as a number, while Excel stored it as text. I changed the copied flow to convert the Forms ID to text before comparing it.

![The first replay added a second row for response ID 6.](screenshots/dedup-replay-duplicate.png)

*The first replay added a second row for response ID 6.*

![After the change, Duplicate found was true and the flow skipped Add a row into a table.](screenshots/dedup-replay-skipped.png)

*After the change, Duplicate found was true and the flow skipped Add a row into a table.*

I submitted a new offboarding request and got one row for ID 7. After setting trigger concurrency to 1 with 10 waiting runs and Excel pagination to 5,000 rows, I replayed ID 7 and it still had one row. That was a sequential test. Simultaneous submissions, other flows writing to the same tracker, and coverage past 5,000 rows are still open. The designer warned that trigger concurrency can’t be turned off once enabled. I returned the experiment to Off and left the original Excel flow On.

![The experiment tracker shows one row for new response ID 7 and the two earlier rows for ID 6.](screenshots/dedup-unique-response.png)

*The experiment tracker shows one row for new response ID 7 and the two earlier rows for ID 6.*

## Trying Microsoft Lists

I set up a separate List with a required, unique response key. The List rejected a duplicate when I tried to add one by hand. It also rejected a duplicate when I replayed a Power Automate Create item action.

![The List form rejected a response key that already existed.](screenshots/list-duplicate-rejected.png)

*The List form rejected a response key that already existed.*

![The Create item replay failed with a duplicate response-key error.](screenshots/list-flow-duplicate-rejected.png)

*The Create item replay failed with a duplicate response-key error.*

I tried two parallel branches with the same fresh key. One succeeded and the other failed with a duplicate error, leaving one item in the List. I couldn’t tell whether the writes reached the List at the same time.

I added a path that tells me to review the run and check the List before retrying. On a duplicate, the review step ran and the overall run stayed Failed. On a fresh key, the write succeeded and the review path was skipped. I haven’t tried a timeout or another kind of write failure.

![Fresh-key test. Create item succeeded, and Compose and Terminate were skipped.](screenshots/synthetic-triage-success.png)

*Fresh-key test. Create item succeeded, and Compose and Terminate were skipped.*

I also tried two copies of the Forms flow. One recorded a receipt using the response ID. The other saved the unique ID, request type, and synthetic first and last names in one List item. Both accepted the first submission and rejected the replay, leaving one item. The copies are back Off. I still need to test recovery when the request is already in the List and the next step never finished.

## What I still need to work out

- Pick lab approvers, record their decisions separately, and test rejection, timeout, and the IT handoff. Decide how the effective date controls when work can start.
- Map roles to groups, licenses, and application access. Confirm the business license and check availability and assignment. My proposed username gives Alex Smith asmith and tries avasmith for Ava Smith if asmith is taken. I still need a rule for a second collision and a check that protects existing accounts.
- Finish offboarding identity checks, retention and recovery steps, and the IT confirmation for manual license removal.
- Check why Lifecycle Workflows returned a 401 in the Entra ID Free trial. Kipu EMR offers federated sign-in by request. I still need to confirm how Kipu EMR and Kipu Compliance support creating and disabling users. Until then, I’ll track those as manual steps.
The intended email local part is lowercase first initial plus full surname. For a collision, the example uses the second person's full first name and surname: Alex Smith gets asmith first; Ava Smith would get avasmith. Separator and further collision handling are not yet specified. An existing account must not be overwritten.

These are design requirements only. Approvals, address checks, account creation and licensing are not automated; named lab approvers and failure handling remain open.
