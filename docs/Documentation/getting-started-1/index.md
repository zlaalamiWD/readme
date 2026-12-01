---
title: Business Workflows
excerpt: ''
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
# Overview

HealthDyne offers two primary prescription intake workflows that enable clients to integrate prescription management and medication fulfillment into their applications.

The appropriate workflow depends on how the prescription enters the HealthDyne pharmacy ecosystem.

This section provides step-by-step guidance for each integration workflow, including the required API interactions, prescription processing activities, and mailbox events that keep your application informed throughout the prescription and fulfillment lifecycle.

## Choose Your Integration Workflow

### Option 1: Electronic Prescription (eRx / Surescripts) or Fax

Use this workflow when HealthDyne is the receiving pharmacy and prescriptions are sent electronically by prescribers through Surescripts or received via fax.

Once HealthDyne receives the prescription, a prescription-received notification is made available to the client through the Mailbox API. The client can then retrieve prescription details and initiate medication fulfillment using the Fill Request API.

### Option 2: Prescription Transfer

Use this workflow when an existing prescription needs to be transferred into the HealthDyne pharmacy ecosystem.

The client initiates the transfer using the Script API and specifies whether the transfer is for a new prescription or a previously filled prescription. Once the transfer is completed and the appropriate notification is received, the client can initiate medication fulfillment.

### Monitoring Prescription and Fill Request Status

Both workflows use HealthDyne's Mailbox API to provide visibility into prescription and fulfillment activities.

Depending on the workflow and processing outcome, clients may receive notifications when:

- A prescription is received or transferred.
- A prescription is discontinued
- A prescription is ready for refill, renewal
- A fill request is submitted or rejected.
- A prescription received in the fillrequest is verified.
- A prescription within fill request is canceled.
- A prescription is clarified and ready for further processing.
- A prescription within fill request is shipped.

Important: A successful API response or fill request submission does not indicate that pharmacy verification or shipment has been completed. Clients should monitor the applicable mailbox events to determine the outcome of each stage.

Refer to the workflow scenarios below for detailed API sequences, event triggers, and expected client actions.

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

# Integration Workflow B - Prescription Transfer

Use this workflow when the prescription is being transferred into the HealthDyne pharmacy ecosystem rather than received directly through the electronic prescription network.

The client initiates the prescription transfer and subsequently requests fulfillment once the transfer has been completed.

#### Step-by-Step Process

Step 1: Create or Update the Patient

The client creates or updates the patient record using the Patient API.

Step 2: Initiate Prescription Transfer

The client submits an Rx Transfer request using the Script API. The request must specify the applicable prescription transfer type, distinguishing between: A new prescription being transferred or a previously filled prescription being transferred. The client must provide all required patient, prescription, and pharmacy information.

Step 3: Monitor Prescription Transfer Completion

HealthDyne processes the transfer request through the applicable pharmacy workflow. Once the transfer is completed, HealthDyne generates the RxTransferred notification in the client mailbox.

Step 4:  Initiate a Fill Request

Upon receiving the RxTransferred event, the client uses the Fill API to request medication fulfillment

Step 5: Monitor Fulfillment Events

The client retrieves mailbox events to track subsequent fulfillment activities, including submission, prescription verification, exceptions, cancellation, and shipment.

#### Key Integration Considerations

- The client initiates the prescription transfer request.
- Transfer initiation does not necessarily indicate transfer completion.
- The client should wait for the RxTransferred notification before initiating fulfillment.
- The prescription must be eligible for fulfillment.
- Clients should monitor mailbox events for processing outcomes and exceptions.

![](https://files.readme.io/1625cf58c956c9cf448bb89122edd114344d9a0222eb39a461c69737e1f7e51e-image.png)
