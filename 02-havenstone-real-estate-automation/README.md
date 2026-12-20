# Havenstone Property Group — Real Estate CRM & Sales Automation

## Project Overview

Havenstone Property Group is a simulated real estate business designed to demonstrate an end-to-end CRM and sales automation system built using GoHighLevel (GHL).

The project automates the customer journey from initial property inquiry through lead qualification, sales agent assignment, follow-up communication, property viewing, and sales pipeline management.

## Business Objectives

- Centralize property inquiries within a CRM.
- Automatically classify leads based on purchase readiness.
- Assign leads to appropriate property sales agents.
- Reduce manual follow-up activities.
- Stop automated follow-ups when prospects respond or book appointments.
- Streamline property viewing and appointment management.
- Track opportunities throughout the sales lifecycle.

## Tools and Technologies

- GoHighLevel CRM
- GHL Workflow Automation
- GHL Forms
- GHL Calendars
- GHL Opportunities and Pipelines
- Custom Fields and Tags
- Conditional Logic and Workflow Loops
- Email Automation
- Internal Notifications
- Automated Task Management
- GitHub Documentation

## Automation Workflows

| ID | Workflow | Purpose |
|---|---|---|
| WF-001 | Lead Capture | Capture property inquiries and create CRM records. |
| WF-002 | Lead Classification | Categorize prospects as Hot, Warm, or Cold. |
| WF-003 | Automated Sales Agent Assignment | Assign leads based on property preferences. |
| WF-004 | Automated Lead Follow-up | Deliver classification-based email follow-ups using workflow loops. |
| WF-005 | Centralized Reply Handler | Detect replies, stop follow-ups, and notify assigned agents. |
| WF-006 | Appointment Booking Automation | Manage viewing confirmations, reminders, and pipeline updates. |
| WF-007 | Appointment Outcome Management | Handle cancellations, no-shows, completed viewings, and follow-up tasks. |

## Customer Journey

```mermaid
flowchart TD
    A[Property Inquiry Form] --> B[Lead Capture]
    B --> C[Lead Classification]
    C --> D[Sales Agent Assignment]
    D --> E[Automated Follow-up]
    E --> F[Customer Reply]
    F --> G[Stop Automated Follow-up]
    G --> H[Agent Engagement]
    H --> I[Customer Books Property Viewing]
    I --> J[Confirmation and Reminder]
    J --> K{Appointment Outcome}
    K -->|Cancelled| L[Return to Qualified]
    K -->|No Show| L
    K -->|Completed| M[Post-Viewing Follow-up Task]
    M --> N[Offer and Negotiation]
    N --> O[Under Contract]
    O --> P[Closed Won]
    N --> Q[Closed Lost]
```

## Key Features

- Automated lead segmentation
- Property-based sales agent routing
- Sequential follow-up loops
- Reply-based workflow termination
- Customer self-service appointment booking
- Appointment confirmation and reminder automation
- Cancellation and no-show handling
- Automated post-viewing task creation
- Sales pipeline and opportunity tracking

## Testing and Validation

The system was tested using simulated property inquiries and test contacts.

Testing covered lead classification, agent assignment, email follow-ups, reply detection, appointment booking, appointment outcomes, task creation, and sales pipeline progression.

An end-to-end sales journey was demonstrated from property inquiry to Closed Won.

## Project Documentation

Supporting documentation will include:

- Business requirements
- CRM configuration
- Workflow specifications
- Automation architecture
- Testing and validation records
- Screenshots and implementation evidence

## Project Status

Core automation implemented and tested in a demonstration environment.

## Disclaimer

This is an independent portfolio demonstration project using a simulated real estate business. It is not a live client deployment. Test records and simulated opportunity values do not represent actual customers or revenue.

## Author

Janessa Balontong

GoHighLevel CRM & Automation Portfolio
