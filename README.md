# Microsoft 365 and Kipu lifecycle automation lab

Status: discovery and design. No automation has been created or run.

## Goal
Explore role-based onboarding and offboarding for Microsoft 365, Kipu EMR and Kipu Compliance using a Microsoft 365 trial lab.

## Proposed flow
1. Receive an approved joiner or leaver event from a source to be defined.
2. Map the role to required access and approvals.
3. Apply and verify Microsoft 365 access changes in a test scope.
4. Use a supported Kipu integration if available; otherwise use a tracked manual step.
5. Record the outcome and verify access against the approved request.

## Discovery
- The trial reports Entra ID Free. Lifecycle Workflows returned a 401 access error; the cause is not confirmed.
- Lifecycle Workflows require appropriate Entra ID Governance licensing and an authorized role.
- Kipu EMR offers federated sign-in by request. SSO alone does not establish automatic provisioning.
- Kipu EMR and Kipu Compliance provisioning capabilities remain to be verified with the vendor.

## Inputs to define
- Authoritative joiner/leaver trigger and approver.
- Role-to-group, license and application access matrix.
- Timing, exceptions, retention and recovery.
- Kipu-supported interfaces and responsibility for manual steps.
- Repository name, visibility and screenshots without private tenant data.

## Lab validation
Use synthetic test identities only. Keep any workflow disabled until its scope and steps are reviewed. Test onboarding, offboarding, failure handling and verification before considering production.


## Screenshot

Lifecycle Workflows returned an access error in the trial. The cause is not yet confirmed.

![Cropped Lifecycle Workflows access error](lifecycle-workflows-access-error.png)
