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

#
