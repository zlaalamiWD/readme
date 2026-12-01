---
title: Prescription Transfers
deprecated: false
hidden: true
metadata:
  robots: index
---
# Integration Workflow- Prescription Transfer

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
