# WF-007: Appointment Outcome Management

## 1. Workflow Information

| Item | Details |
|---|---|
| Workflow ID | WF-007 |
| Workflow Name | Appointment Outcome Management |
| Platform | GoHighLevel |
| Category | Appointment Lifecycle Management |
| Execution Type | Event-Driven and Conditional |
| Implementation Status | Implemented and Tested |

## 2. Business Purpose

Automatically process property viewing appointment outcomes and initiate appropriate customer relationship management and sales activities.

The workflow ensures that cancelled, missed, and completed appointments are handled consistently without requiring manual administrative processing for every appointment.

## 3. Business Objectives

- Stop unnecessary appointment reminders.
- Maintain accurate appointment-related contact tags.
- Notify responsible sales agents.
- Recover sales opportunities after unsuccessful appointments.
- Create actionable tasks after completed property viewings.
- Support continued human-led sales engagement.

## 4. Workflow Triggers

| Trigger Type | Appointment Status |
|---|---|
| Appointment Status | Cancelled |
| Appointment Status | No Show |
| Appointment Status | Completed |

The workflow handles appointment outcomes associated with the Havenstone - Property Viewing calendar.

## 5. Determine Appointment Outcome

The workflow evaluates the appointment status and routes the contact to the appropriate outcome branch.

| Branch | Purpose |
|---|---|
| Cancelled | Process cancelled property viewings. |
| No Show | Process missed property viewings. |
| Completed | Initiate post-viewing sales activities. |
| None | End workflow without additional actions. |

## 6. Cancelled Appointment Branch

### Action Sequence

| Sequence | Action Name | Action Type |
|---|---|---|
| 1 | Stop Property Viewing Reminders | Remove from Workflow |
| 2 | Clear Property Viewing Booked Tag | Remove Contact Tag |
| 3 | Mark Property Viewing Cancelled | Add Contact Tag |
| 4 | Notify Agent of Viewing Cancellation | Internal Notification |
| 5 | Find Cancelled Viewing Opportunity | Find Opportunity |
| 6 | Return Opportunity to Qualified | Update Opportunity |

### Contact Tag Updates

| Operation | Tag |
|---|---|
| Remove | havenstone-viewing-booked |
| Add | havenstone-viewing-cancelled |

### Reminder Management

Remove the contact from WF-006: Appointment Booking Automation to prevent pending reminders for the cancelled appointment.

### Opportunity Management

If a matching opportunity is found, return the eligible opportunity to the Qualified pipeline stage.

If no matching opportunity is found, end the opportunity update branch.

### Business Purpose

A cancelled property viewing does not necessarily indicate that the prospect is no longer interested.

Returning the opportunity to Qualified allows the sales agent to reconnect with the prospect and discuss alternative viewing arrangements.

## 7. No Show Appointment Branch

### Action Sequence

| Sequence | Action Name | Action Type |
|---|---|---|
| 1 | Stop No-Show Viewing Reminders | Remove from Workflow |
| 2 | Clear Property Viewing Booked Tag | Remove Contact Tag |
| 3 | Mark Property Viewing No-Show | Add Contact Tag |
| 4 | Notify Agent of Viewing No-Show | Internal Notification |
| 5 | Find No-Show Viewing Opportunity | Find Opportunity |
| 6 | Return No-Show Opportunity to Qualified | Update Opportunity |

### Contact Tag Updates

| Operation | Tag |
|---|---|
| Remove | havenstone-viewing-booked |
| Add | havenstone-viewing-no-show |

### Reminder Management

Remove the contact from pending WF-006 appointment reminder automation when applicable.

### Opportunity Management

If a matching opportunity is found, return the eligible opportunity to the Qualified pipeline stage.

If no matching opportunity is found, end the opportunity update branch.

### Business Purpose

A missed appointment requires further assessment rather than immediate opportunity closure.

The assigned sales agent can contact the prospect, determine the reason for the missed viewing, and assess whether rescheduling is appropriate.

## 8. Completed Appointment Branch

### Action Sequence

| Sequence | Action Name | Action Type |
|---|---|---|
| 1 | Stop Completed Viewing Reminders | Remove from Workflow |
| 2 | Clear Property Viewing Booked Tag | Remove Contact Tag |
| 3 | Mark Property Viewing Completed | Add Contact Tag |
| 4 | Notify Agent of Completed Viewing | Internal Notification |
| 5 | Create Post-Viewing Follow-up Task | Add Task |

### Contact Tag Updates

| Operation | Tag |
|---|---|
| Remove | havenstone-viewing-booked |
| Add | havenstone-viewing-completed |

### Reminder Management

Remove the contact from pending WF-006 appointment reminder automation when applicable.

### Internal Notification

Notify the assigned sales agent that the property viewing has been completed.

### Business Purpose

A completed property viewing represents a transition from appointment management to active sales engagement.

The workflow creates a structured follow-up task rather than automatically assuming that the prospect is ready to make an offer.

## 9. Automated Task Configuration

| Setting | Configuration |
|---|---|
| Action Name | Create Post-Viewing Follow-up Task |
| Task Title | Follow Up After Property Viewing |
| Assigned User | Contact Owner |
| Task Timing | Following day |

### Task Description

Contact the client to collect property viewing feedback, assess purchase interest, discuss next steps, and update the opportunity stage.

### Task Objectives

- Collect customer feedback.
- Evaluate property suitability.
- Assess purchase interest.
- Discuss potential offers.
- Determine appropriate next steps.
- Update the sales opportunity.

The task establishes clear accountability for post-viewing sales activities.

## 10. Functional Workflow Diagram

```mermaid
flowchart TD
    A[Appointment Status Changed] --> B{Determine Appointment Outcome}

    B -->|Cancelled| C[Stop Pending Reminders]
    C --> D[Clear Booked Tag]
    D --> E[Apply Cancelled Tag]
    E --> F[Notify Assigned Agent]
    F --> G[Find Matching Opportunity]
    G --> H{Opportunity Found?}
    H -->|Yes| I[Return to Qualified]
    H -->|No| Z[End Workflow]

    B -->|No Show| J[Stop Pending Reminders]
    J --> K[Clear Booked Tag]
    K --> L[Apply No-Show Tag]
    L --> M[Notify Assigned Agent]
    M --> N[Find Matching Opportunity]
    N --> O{Opportunity Found?}
    O -->|Yes| P[Return to Qualified]
    O -->|No| Z

    B -->|Completed| Q[Stop Pending Reminders]
    Q --> R[Clear Booked Tag]
    R --> S[Apply Completed Tag]
    S --> T[Notify Assigned Agent]
    T --> U[Create Post-Viewing Follow-up Task]
    U --> V[Human-Led Sales Engagement]

    B -->|None| Z

    I --> Z
    P --> Z
    V --> Z
```

## 11. Appointment Lifecycle Management

| Appointment Status | Contact Tag | Opportunity Action |
|---|---|---|
| Confirmed | havenstone-viewing-booked | Move to Property Viewing through WF-006 |
| Cancelled | havenstone-viewing-cancelled | Return eligible opportunity to Qualified |
| No Show | havenstone-viewing-no-show | Return eligible opportunity to Qualified |
| Completed | havenstone-viewing-completed | Create follow-up task for manual sales progression |

Previous appointment outcome tags are cleared by WF-006 when a new confirmed booking occurs.

## 12. Workflow Dependencies

| Related Workflow | Relationship |
|---|---|
| WF-001: Lead Capture | Establishes the original sales opportunity. |
| WF-003: Sales Agent Assignment | Provides contact ownership for notifications and tasks. |
| WF-006: Appointment Booking | Manages confirmed bookings and receives reminder removal actions. |

## 13. Human-Led Sales Progression

After a completed property viewing, the assigned sales agent evaluates the prospect's interest and determines the appropriate sales pipeline stage.

Potential sales progression includes:

- Offer / Negotiation
- Under Contract
- Closed Won
- Closed Lost
- Long-Term Nurturing

These stages require human judgment and are not automatically determined solely by appointment completion.

This design prevents premature sales progression and maintains appropriate agent control over business decisions.

## 14. Testing and Validation

| Test ID | Scenario | Observed Result | Status |
|---|---|---|---|
| AO-001 | Cancelled appointment trigger | Correct branch executed | Passed |
| AO-002 | Cancellation tag management | Configured actions executed | Passed |
| AO-003 | Cancellation opportunity recovery | Opportunity returned to Qualified | Passed |
| AO-004 | No-show appointment trigger | Correct branch executed | Passed |
| AO-005 | No-show tag management | Configured actions executed | Passed |
| AO-006 | No-show opportunity recovery | Opportunity returned to Qualified | Passed |
| AO-007 | Completed appointment trigger | Correct branch executed | Passed |
| AO-008 | Completed viewing tag management | Configured actions executed | Passed |
| AO-009 | Completed viewing notification | Assigned agent received notification | Passed |
| AO-010 | Post-viewing task creation | Task created successfully | Passed |
| AO-011 | Task ownership | Task assigned to responsible agent | Passed |

## 15. Test Execution Summary

### Test Contact: James Havenstone Test

Scenario: Cancelled Property Viewing

Observed results:

- Cancellation branch executed.
- Configured reminder removal action executed.
- Appointment tag management actions executed.
- Agent notification action executed.
- Opportunity returned to Qualified.

Result: Passed

### Test Contact: Sophia Havenstone Test

Scenario: No Show Property Viewing

Observed results:

- No-show branch executed.
- Appointment tag management actions executed.
- Agent notification action executed.
- Opportunity returned to Qualified.
- WF-006 recorded removal associated with the appointment status change.

Result: Passed

### Test Contact: Olivia Havenstone Test

Scenario: Completed Property Viewing

Observed results:

- Completed appointment branch executed.
- Appointment tag management actions executed.
- Assigned agent received the completed viewing notification.
- Post-viewing follow-up task was created.
- Task was assigned to James Wilson.
- Sales opportunity subsequently progressed through manual sales stages to Closed Won.

Result: Passed

The appointment was manually marked as completed for demonstration purposes.

## 16. End-to-End Sales Outcome

The completed viewing test continued through the human-led sales process.

| Item | Demonstration Result |
|---|---|
| Test Contact | Olivia Havenstone Test |
| Assigned Agent | James Wilson |
| Appointment Outcome | Completed |
| Follow-up Task | Created |
| Final Pipeline Stage | Closed Won |
| Opportunity Status | Won |
| Opportunity Value | 650,000 (Simulated) |

The opportunity value represents demonstration data and does not constitute actual business revenue.

## 17. Exception Handling

Potential exceptions include:

- Missing active opportunity.
- Missing contact ownership.
- Inactive assigned agent.
- Appointment status changes occurring repeatedly.
- Multiple appointments associated with one contact.
- Pending reminders already completed or removed.
- Duplicate task creation following repeated status changes.

These scenarios should be reviewed through workflow execution logs and additional production-specific testing.

## 18. Maintenance Considerations

- Verify appointment status trigger filters.
- Maintain consistent appointment tag naming.
- Review opportunity lookup conditions.
- Verify backward pipeline movement settings.
- Confirm assigned agent notification settings.
- Verify task ownership and due dates.
- Review repeated appointment status changes.
- Test rescheduling and multiple appointment scenarios.
- Review duplicate task prevention requirements.
- Monitor workflow execution logs.

## 19. Architecture Benefits

- Separates appointment booking from outcome processing.
- Centralizes appointment exception handling.
- Maintains consistent contact lifecycle indicators.
- Supports recovery of cancelled and missed appointments.
- Establishes actionable post-viewing responsibilities.
- Preserves human control over sales decisions.
- Improves workflow maintainability.

## 20. Business Value

- Reduces manual appointment administration.
- Helps prevent outdated appointment reminders.
- Improves visibility into appointment outcomes.
- Supports recovery of potential sales opportunities.
- Establishes sales agent accountability.
- Enables consistent post-viewing follow-up.
- Supports structured sales pipeline management.

## 21. Implementation Evidence

Supporting evidence includes:

- Appointment status trigger configuration.
- Conditional outcome branches.
- Contact tag management actions.
- Workflow removal actions.
- Opportunity stage updates.
- Internal agent notifications.
- Automated follow-up task records.
- Workflow execution logs.
- Simulated Closed Won opportunity records.

All publicly shared evidence must exclude personal information, confidential account details, and private booking links.
