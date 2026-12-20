# WF-006: Appointment Booking Automation

## 1. Workflow Information

| Item | Details |
|---|---|
| Workflow ID | WF-006 |
| Workflow Name | Appointment Booking Automation |
| Platform | GoHighLevel |
| Category | Appointment Management |
| Execution Type | Event-Driven and Time-Based |
| Implementation Status | Implemented and Functionally Tested |

## 2. Business Purpose

Automate property viewing appointment management after a prospective buyer confirms a booking.

The workflow coordinates customer confirmations, scheduled reminders, sales agent notifications, contact tag management, and opportunity stage updates.

It also prevents unnecessary lead nurturing emails after a property viewing has been scheduled.

## 3. Customer Booking Process

The property viewing process combines human-led sales engagement with automated appointment management.

1. The prospect responds to a follow-up email.
2. The assigned sales agent receives an internal notification.
3. The agent communicates with the prospect.
4. The agent provides the property viewing booking link.
5. The prospect selects an available appointment.
6. The confirmed appointment triggers WF-006.

This approach allows customers to select appointments based on their availability without requiring the sales agent to manually coordinate every booking.

## 4. Calendar Configuration

| Setting | Configuration |
|---|---|
| Calendar Name | Havenstone - Property Viewing |
| Appointment Duration | 30 minutes |
| Available Days | Monday to Saturday |
| Configured Availability | 10:00 AM - 7:00 PM |
| Calendar Team Member | Janessa |
| Booking Method | Customer Self-Service |
| Reminder Schedule | 1 hour before appointment |

The calendar provides available appointment slots based on its configured availability.

## 5. Workflow Trigger

| Setting | Configuration |
|---|---|
| Trigger Type | Appointment Status |
| Trigger Name | Havenstone Property Viewing Booked |
| Enrollment | Contact Only |
| Event Type | Normal |
| Appointment Status | Confirmed |
| Calendar | Havenstone - Property Viewing |

The workflow is scoped to confirmed appointments associated with the designated property viewing calendar.

## 6. Workflow Actions

| Sequence | Action Name | Action Type |
|---|---|---|
| 1 | Mark Property Viewing Booked | Add Contact Tag |
| 2 | Clear Previous Viewing Outcome Tags | Remove Contact Tags |
| 3 | Stop Automated Lead Follow-up | Remove from Workflow |
| 4 | Find Active Havenstone Opportunity | Find Opportunity |
| 5 | Move Opportunity to Viewing Scheduled | Update Opportunity |
| 6 | Notify Agent of Property Viewing | Internal Notification |
| 7 | Send Property Viewing Confirmation | Send Email |
| 8 | Wait Until Scheduled Appointment | Wait |
| 9 | Send Property Viewing Reminder | Send Email |

Opportunity updates depend on whether a matching active opportunity is found.

## 7. Contact Tag Management

### Mark Property Viewing Booked

| Setting | Configuration |
|---|---|
| Action Type | Add Contact Tag |
| Tag | havenstone-viewing-booked |

Purpose:

Identify contacts with confirmed property viewing appointments.

### Clear Previous Viewing Outcome Tags

| Setting | Configuration |
|---|---|
| Action Type | Remove Contact Tags |
| Remove All Tags | Disabled |

Tags removed:

- havenstone-viewing-cancelled
- havenstone-viewing-no-show
- havenstone-viewing-completed

Purpose:

Clear previous appointment outcome indicators when a new property viewing is confirmed.

This maintains consistent appointment lifecycle tracking without removing unrelated contact tags.

## 8. Stop Automated Lead Follow-up

| Setting | Configuration |
|---|---|
| Action Type | Remove from Workflow |
| Target Workflow | WF-004: Automated Lead Follow-up |

Purpose:

Stop active lead nurturing communication once the prospect has booked a property viewing.

This provides an additional workflow termination mechanism for prospects who book an appointment without first replying to a follow-up email.

## 9. Opportunity Lookup

**Action Name:** Find Active Havenstone Opportunity

The workflow searches for an active opportunity associated with the Havenstone property sales pipeline.

### Opportunity Found

Proceed with the configured opportunity stage update.

### Opportunity Not Found

Do not update an unrelated opportunity or create an unnecessary replacement opportunity.

The final no-opportunity branch routing should be verified against the published workflow configuration.

## 10. Opportunity Stage Update

| Setting | Configuration |
|---|---|
| Action Name | Move Opportunity to Viewing Scheduled |
| Action Type | Update Opportunity |
| Pipeline | Havenstone - Property Sales Pipeline |
| Destination Stage | Property Viewing |
| Allow Movement to Previous Stage | Disabled |

Purpose:

Reflect the confirmed property viewing appointment within the sales pipeline.

The action updates the identified opportunity rather than creating a separate opportunity.

## 11. Internal Agent Notification

| Setting | Configuration |
|---|---|
| Action Name | Notify Agent of Property Viewing |
| Notification Title | New Property Viewing Booked |
| Recipient Type | Assigned Owners |
| Assigned Owner | Contact Owner |

Purpose:

Notify the responsible sales agent that the prospect has scheduled a property viewing.

The notification supports appointment preparation and sales accountability.

## 12. Customer Confirmation Email

**Action Name:** Send Property Viewing Confirmation

Purpose:

Confirm that the customer's property viewing appointment has been successfully scheduled.

The confirmation communication supports:

- Appointment acknowledgment.
- Customer awareness of the scheduled viewing.
- Preparation for the upcoming appointment.
- Consistent customer communication.

## 13. Appointment Reminder Configuration

| Setting | Configuration |
|---|---|
| Wait Type | Appointment-Based Wait |
| Reference Event | Scheduled Appointment |
| Execution Time | 1 hour before appointment |
| Past-Date Handling | Skip outbound communication |

The reminder schedule is based on the actual appointment date and time rather than a fixed delay from workflow enrollment.

This allows the reminder to align with the customer's selected appointment.

If the configured reminder time has already passed, outdated outbound reminder communication is skipped.

## 14. Functional Workflow Diagram

```mermaid
flowchart TD
    A[Customer Books Property Viewing] --> B[Confirmed Appointment Trigger]
    B --> C[Apply Viewing Booked Tag]
    C --> D[Clear Previous Viewing Outcome Tags]
    D --> E[Stop WF-004 Lead Follow-up]
    E --> F[Find Active Havenstone Opportunity]

    F --> G{Opportunity Found?}

    G -->|Yes| H[Move Opportunity to Property Viewing]
    H --> I[Notify Assigned Sales Agent]
    I --> J[Send Appointment Confirmation]
    J --> K[Wait Until 1 Hour Before Appointment]
    K --> L{Reminder Time Already Passed?}

    L -->|No| M[Send Appointment Reminder]
    L -->|Yes| N[Skip Outbound Reminder]

    M --> O[End Workflow]
    N --> O

    G -->|No| P[No Opportunity Update]
    P --> Q[Configured Exception Route]
```

## 15. Appointment Lifecycle Integration

WF-006 manages confirmed property viewing appointments.

WF-007 manages subsequent appointment outcomes.

| Appointment Event | Responsible Workflow |
|---|---|
| Confirmed | WF-006 |
| Cancelled | WF-007 |
| No Show | WF-007 |
| Completed | WF-007 |

WF-007 removes contacts from pending WF-006 reminder automation when applicable.

This separation keeps appointment booking and appointment outcome management independently maintainable.

## 16. Workflow Dependencies

| Related Workflow | Relationship |
|---|---|
| WF-001: Lead Capture | Establishes contact and opportunity records. |
| WF-003: Sales Agent Assignment | Provides contact ownership for notifications. |
| WF-004: Automated Lead Follow-up | Receives external workflow removal actions. |
| WF-005: Centralized Reply Handler | Supports the sales handoff before appointment booking. |
| WF-007: Appointment Outcome Management | Processes appointment outcomes and stops pending reminders. |

## 17. Expected Outputs

- Confirmed appointment detected.
- Viewing booked tag applied.
- Previous appointment outcome tags cleared.
- Active lead follow-up stopped when applicable.
- Matching opportunity updated to Property Viewing.
- Assigned sales agent notified.
- Customer confirmation email sent.
- Appointment reminder scheduled.

## 18. Testing and Validation

| Test ID | Scenario | Result |
|---|---|---|
| AB-001 | Customer self-service booking | Passed |
| AB-002 | Confirmed appointment trigger | Passed |
| AB-003 | Viewing booked tag assignment | Passed |
| AB-004 | Previous outcome tag removal action | Executed |
| AB-005 | Lead follow-up removal action | Executed |
| AB-006 | Active opportunity lookup | Passed |
| AB-007 | Opportunity stage update | Passed |
| AB-008 | Agent notification execution | Passed |
| AB-009 | Customer confirmation email receipt | Passed |
| AB-010 | Appointment-based reminder scheduling | Passed |
| AB-011 | Assigned agent notification receipt | Passed |
| AB-012 | Scheduled reminder delivery | User-confirmed during final QA |

## 19. End-to-End Test Summary

| Item | Observed Result |
|---|---|
| Test Contact | Olivia Havenstone Test |
| Lead Classification | Hot |
| Preferred Property Type | House |
| Assigned Sales Agent | James Wilson |
| Booking Method | Customer Self-Service |
| Appointment Date | December 22, 2026 |
| Appointment Time | 10:00 AM |
| Appointment Status | Confirmed |
| Opportunity Stage | Property Viewing |
| Confirmation Email | Received |
| Agent Notification | Received |
| Reminder Wait | Scheduled |

The test demonstrated successful integration between lead management, sales agent engagement, appointment booking, and opportunity management.

## 20. Exception Handling

Potential exceptions include:

- No matching active opportunity.
- Missing contact ownership.
- Appointment cancellation before the reminder.
- Appointment completion before the reminder.
- Reminder execution time already passed.
- Calendar availability changes.
- Email delivery failure.

Appointment outcome exceptions are handled through WF-007 where applicable.

## 21. Maintenance Considerations

- Verify calendar availability and business timezone.
- Maintain active calendar team members.
- Verify appointment trigger filters.
- Review opportunity lookup conditions.
- Confirm customer email templates.
- Verify agent notification recipients.
- Review calendar-native notifications to prevent duplicate messages.
- Test appointment rescheduling and repeated bookings.
- Verify reminder delivery using actual scheduled appointments.
- Review the no-opportunity branch before production deployment.

## 22. Business Value

- Reduces manual appointment coordination.
- Enables customer self-service scheduling.
- Automates appointment confirmations.
- Supports timely appointment reminders.
- Maintains sales pipeline visibility.
- Improves sales agent awareness.
- Helps prevent unnecessary lead nurturing communication.

## 23. Implementation Evidence

Supporting implementation evidence includes:

- Calendar configuration.
- Appointment trigger settings.
- Workflow action configuration.
- Confirmed appointment records.
- Contact tag updates.
- Opportunity stage updates.
- Customer confirmation email receipts.
- Internal agent notifications.
- Appointment-based waiting logs.

Public implementation evidence must exclude private booking links, personal contact information, and confidential account identifiers.
