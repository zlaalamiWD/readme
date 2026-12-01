---
title: Electronic Prescription Intake
deprecated: false
hidden: true
metadata:
  robots: index
---
# Integration Workflow A- HD as Prescription Intake Pharmacy (eRx / Surescripts/Fax)

Use this workflow when HealthDyne is the receiving pharmacy and the prescriber sends an electronic prescription through Surescripts or fax.

The client is responsible for establishing the patient record, retrieving prescription information, initiating a fill request, and monitoring fulfillment events.

#### Step-by-Step Process

Step 1: Create or Update the Patient

The client creates or updates the patient record using the Patient API. HealthDyne maintains the patient record using the associated patientKey.

Step 2: HealthDyne Receives the Electronic Prescription or fax

The prescriber sends the prescription electronically through Surescripts to HealthDyne. When HealthDyne receives and processes the prescription, it associates the prescription with the appropriate patient. HealthDyne generates a unique scriptKey for the prescription. The prescription is associated with the client's patientKey.

HealthDyne generates an RxReceived event in the client's mailbox.

Step 3:  Retrieve Prescription Details

Upon receiving the RxReceived notification, the client may use the scriptKey to query the Script API. This allows the client to retrieve the prescription details.

Step 4:  Initiate a Fill Request

When the prescription is received, it becomes eligible for fulfillment, the client initiates a fill request using the Fill API.

Step 5: Monitor Fulfillment Events

The client retrieves mailbox events to monitor the fill request throughout the pharmacy lifecycle, including submission, verification, issues, cancellation, or shipment. NOTE: Each mailbox event batchID must be acknowledged before calling the Mailbox endpoint again

#### Key Integration Considerations

- The patient record must exist and be correctly associated with the incoming prescription.
- The client should use the scriptKey provided through the prescription-received workflow when retrieving prescription details.
- An RxReceived event does not mean the prescription has been verified or shipped.
- Fill request submission and pharmacy fulfillment are separate processing stages.
- Clients should use the Mailbox API to monitor the applicable outcome of each stage.

  ![](https://files.readme.io/36447b551d3c36abbccc3c4d094d6cf765efe0bc5ae324d1ef1a376f66561941-image.png)

#
