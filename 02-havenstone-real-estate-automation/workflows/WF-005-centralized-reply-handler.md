# WF-005: Centralized Reply Handler

## 1. Workflow Information

| Item | Details |
|---|---|
| Workflow ID | WF-005 |
| Workflow Name | Centralized Reply Handler |
| Platform | GoHighLevel |
| Category | Customer Engagement |
| Execution Type | Event-Driven |
| Implementation Status | Implemented and Tested |

## 2. Business Purpose

Automatically detect customer replies to automated lead follow-up emails, stop unnecessary follow-up communication, and notify the responsible sales agent.

The workflow provides a centralized mechanism for transitioning prospects from automated nurturing to human-led sales engagement.

## 3. Business Problem

Without centralized reply handling, prospects may continue receiving automated follow-up emails after responding to previous messages.

This can result in:

- Redundant customer communication.
- Poor customer experience.
- Delayed sales agent responses.
- Unnecessary workflow complexity.
- Missed sales engagement opportunities.

WF-005 addresses these challenges through event-driven workflow termination and internal notifications.

## 4. Workflow Trigger

| Setting | Configuration |
|---|---|
| Trigger Type | Customer Replied |
| Replied to Workflow | WF-004: Automated Lead Follow-up |
| Reply Channel | Email |

The trigger specifically handles email replies associated with the automated lead follow-up workflow.

Replies from unrelated workflows or other communication channels are outside the configured trigger scope.

## 5. Workflow Actions

| Sequence | Action Name | Action Type |
|---|---|---|
| 1 | Mark Lead as Replied | Add Contact Tag |
| 2 | Stop Automated Follow-up | Remove from Workflow |
| 3 | Notify Assigned Sales Agent | Internal Notification |

## 6. Action Configuration

### Action 1: Mark Lead as Replied

| Setting | Configuration |
|---|---|
| Action Type | Add Contact Tag |
| Tag | havenstone-replied |

Purpose:

Identify prospects who have responded to automated follow-up communication.

The reply tag also supports eligibility validation within the lead follow-up workflow.

### Action 2: Stop Automated Follow-up

| Setting | Configuration |
|---|---|
| Action Type | Remove from Workflow |
| Target Workflow | WF-004: Automated Lead Follow-up |

Purpose:

Remove the contact from the active automated follow-up sequence.

This prevents remaining follow-up actions from executing after a qualifying customer reply, provided the contact is still enrolled in WF-004.

Previously sent emails cannot be recalled.

### Action 3: Notify Assigned Sales Agent

| Setting | Configuration |
|---|---|
| Action Type | Internal Notification |
| Notification Title | Havenstone Lead Replied |
| Recipient Type | Assigned Owners |
| Assigned Owner | Contact Owner |
| Redirect Page | Conversation |

Purpose:

Notify the responsible sales agent that the prospect has responded and requires attention.

The conversation redirect provides access to the customer communication for further engagement.

## 7. Functional Workflow Diagram

```mermaid
flowchart TD
    A[Customer Replies to Follow-up Email] --> B[Customer Replied Trigger]
    B --> C[Mark Lead as Replied]
    C --> D[Apply havenstone-replied Tag]
    D --> E[Remove Contact from WF-004]
    E --> F[Notify Assigned Sales Agent]
    F --> G[Agent Reviews Conversation]
    G --> H[Human-Led Sales Engagement]
```

## 8. Centralized Event Handling Architecture

```mermaid
flowchart LR
    A[Hot Lead Follow-up] --> D[Customer Reply]
    B[Warm Lead Follow-up] --> D
    C[Cold Lead Follow-up] --> D

    D --> E[WF-005 Centralized Reply Handler]

    E --> F[Apply Reply Tag]
    E --> G[Stop WF-004]
    E --> H[Notify Contact Owner]
```

A single reply-handling workflow supports all three lead classification strategies.

This eliminates the need to duplicate reply detection and notification actions across individual follow-up branches.

## 9. Workflow Dependencies

| Related Workflow | Relationship |
|---|---|
| WF-003: Sales Agent Assignment | Establishes contact ownership for internal notifications. |
| WF-004: Automated Lead Follow-up | Provides the monitored follow-up emails and receives external removal actions. |
| WF-006: Appointment Booking | Supports the subsequent property viewing process after agent engagement. |

## 10. Expected Outputs

- Qualifying customer reply detected.
- havenstone-replied tag applied.
- Active automated follow-up enrollment terminated.
- Assigned sales agent notified.
- Customer conversation available for manual engagement.

## 11. Testing and Validation

| Test ID | Scenario | Observed Result | Status |
|---|---|---|---|
| RH-001 | Customer replies to follow-up email | Reply handler triggered | Passed |
| RH-002 | Reply tag assignment | havenstone-replied tag applied | Passed |
| RH-003 | Hot Lead replies during active follow-up | Contact externally removed from WF-004 | Passed |
| RH-004 | Warm Lead replies before second email | Remaining follow-up prevented | Passed |
| RH-005 | Internal notification execution | Notification action executed | Passed |
| RH-006 | Assigned agent notification receipt | Notification received by assigned agent | Passed |
| RH-007 | Reply after follow-up completion | Reply handler actions executed | Passed |

## 12. Test Execution Summary

### Test Contact: James Havenstone Test

- Classification: Hot
- Customer Reply: YES
- Follow-up workflow was active during the reply.
- WF-005 detected the customer response.
- Reply tag was applied.
- WF-004 execution logs recorded external workflow removal.
- Internal notification action executed.

Result: Passed

### Test Contact: Emma Havenstone Test

- Classification: Warm
- Customer replied after receiving the first follow-up email.
- WF-005 detected the reply.
- Contact was removed from WF-004 during the first iteration waiting period.
- The second follow-up email was prevented.

Result: Passed

### Test Contact: Olivia Havenstone Test

- Classification: Hot
- Customer Reply: YES
- WF-005 executed successfully during end-to-end testing.
- Reply tag was applied.
- Assigned sales agent received the internal notification.

The reply occurred after WF-004 had completed its follow-up sequence. This test validates reply detection and notification handling rather than interruption of an active follow-up sequence.

Result: Passed

## 13. Human-Led Sales Handoff

After receiving the internal notification, the assigned sales agent is responsible for:

1. Reviewing the customer conversation.
2. Understanding the prospect's requirements.
3. Responding to the customer.
4. Assessing purchase interest.
5. Providing the property viewing booking link when appropriate.
6. Supporting the next stage of the sales process.

The prospect selects an available appointment through the property viewing calendar.

This approach maintains human involvement in sales conversations while automating repetitive administrative activities.

## 14. Exception Handling

Potential exceptions include:

- Contact does not have an assigned owner.
- Reply originates from an unrelated workflow.
- Reply is received through an unsupported communication channel.
- Follow-up workflow has already completed.
- Assigned user account is inactive.
- Internal notification permissions are incorrectly configured.

CRM administrators should review workflow execution logs, contact ownership, and user notification settings when troubleshooting these scenarios.

## 15. Architecture Benefits

- Centralized reply detection.
- Reduced duplicated workflow logic.
- Separation of lead nurturing and reply handling.
- Reusable event-driven termination.
- Consistent agent notifications.
- Improved workflow maintainability.
- Clear transition from automation to human engagement.

## 16. Maintenance Considerations

- Verify the monitored workflow remains WF-004.
- Review supported reply channels.
- Maintain consistent reply tag naming.
- Verify contact ownership.
- Maintain active sales agent accounts.
- Test workflow removal after follow-up modifications.
- Verify actual notification receipt.
- Review repeated-reply behavior and workflow re-entry settings before production deployment.

## 17. Business Value

- Helps prevent unnecessary follow-up emails.
- Supports timely customer engagement.
- Reduces repetitive administrative activities.
- Improves sales agent visibility.
- Establishes a structured sales handoff.
- Supports a more consistent customer experience.

## 18. Implementation Evidence

Supporting evidence includes:

- Customer reply trigger configuration.
- Workflow action configuration.
- Customer email replies.
- Contact tag updates.
- External workflow removal logs.
- Internal notification execution logs.
- Assigned sales agent notification receipts.

Public implementation evidence must exclude personal contact information and confidential account details.
