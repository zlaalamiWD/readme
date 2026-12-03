---
title: Fill Request & Fulfillment
deprecated: false
hidden: true
metadata:
  robots: index
---
he HealthDyne Fill Request API allows clients to initiate fulfillment for eligible prescriptions available within the HealthDyne pharmacy ecosystem.

Prescriptions may enter HealthDyne through electronic prescription intake (Surescripts/Fax) or through a prescription transfer.

Once the prescription is available, the client can submit a Fill Request API request with the required prescription, patient, coverage, and fulfillment information.

A valid request returns HTTP 200 and proceeds to pharmacy order processing. A request that fails validation returns HTTP 400 with the applicable error information.

As the order progresses, HealthDyne generates mailbox events to keep the client informed of pharmacy verification, fulfillment, cancellation, and shipment outcomes.

Use this workflow when your application needs to:

- Initiate fulfillment for an eligible prescription.
- Submit multiple prescriptions for fulfillment.
- Determine whether an order has been created.
- Track the outcome of fulfillment.
- Handle pharmacy issues, clarifications, or cancellations.
- Retrieve shipment information.

Prerequisites

Before submitting a fill request:

- The patient must exist in HealthDyne.
- The prescription must have been received or transferred.
- The necessary prescription identifiers must be available.
- The prescription must be eligible for fulfillment.
- Required insurance, payment, and shipping information must be supplied.
- The client must be configured for the applicable pharmacy workflow.
