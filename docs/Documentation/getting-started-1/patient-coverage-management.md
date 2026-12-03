---
title: Patient & Coverage Management
deprecated: false
hidden: true
metadata:
  robots: index
---
HealthDyne's Patient and Insurance APIs enable clients to manage patient information and maintain coverage details used during prescription processing and medication fulfillment.

Before initiating fulfillment, clients should ensure that the correct patient information and applicable insurance coverage are available.

# Patient Registration and Updates

When to Use: Use this workflow when a patient needs to be registered or their existing information needs to be updated.

Workflow

Step 1: Identify Patient

Determine whether the patient already exists in your integration.

Step 2: Create or Update Patient

The client submits the appropriate Patient API request using its assigned patientKey.

Step 3: HealthDyne Validates Request

HealthDyne validates the submitted patient information.

Step 4: Receive API Response

The client receives the applicable API response indicating the outcome.

Step 5: Maintain Patient Association

The client uses the same patientKey for subsequent prescription, coverage and fulfillment interactions.

Common Examples

- Register a new patient.
- Update patient demographic information.
- Find a patient
- Retrieve an existing patient record.

# Primary Insurance Coverage

Allow clients to add or modify the primary insurance coverage associated with a patient (if allicable)

Workflow

Step 1: Identify Patient- The client identifies the patient using the applicable patient identifier.

Step 2: Determine Coverage Action- Identify whether the coverage needs to be added, updated, or removed.

Step 3: Submit Insurance API Request- The client submits the appropriate Insurance API request.

Coverage information may include:

- BIN.
- PCN.
- Group Number.
- Insurance Member ID.
- Policyholder information.
- Coverage designation.

Refer to the Insurance API schema for mandatory and optional attributes.

Step 4: Coverage Information Is Updated- The supported coverage update is processed.

Step 5: Client Confirms Outcome -The client reviews the API response and retrieves current insurance information when necessary and provide it at time of fill request/order creation.
