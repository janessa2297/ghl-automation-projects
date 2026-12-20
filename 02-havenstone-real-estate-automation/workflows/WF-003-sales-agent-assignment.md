# WF-003: Automated Sales Agent Assignment

## 1. Workflow Information

| Item | Details |
|---|---|
| Workflow ID | WF-003 |
| Workflow Name | Automated Sales Agent Assignment |
| Platform | GoHighLevel |
| Category | Lead Distribution |
| Execution Type | Event-Driven and Conditional |
| Implementation Status | Implemented and Tested |

## 2. Business Purpose

Automatically distribute incoming property leads to appropriate sales agents based on their preferred property type.

The workflow establishes clear lead ownership, reduces manual assignment activities, and supports timely customer engagement.

## 3. Workflow Trigger

| Setting | Configuration |
|---|---|
| Trigger Type | Opportunity Created |
| Target Pipeline | Havenstone - Property Sales Pipeline |
| Entry Event | Creation of a property sales opportunity |

## 4. Required Configuration

- Active sales agent user accounts.
- Configured property specialists.
- Preferred Property Type custom field.
- Havenstone property sales pipeline.
- Round Robin assignment configuration.
- Manual assignment review process.

## 5. Assignment Logic

The workflow evaluates the Preferred Property Type custom field and routes the lead to the appropriate assignment branch.

| Branch | Assignment Strategy |
|---|---|
| House | Assign to the designated house specialist. |
| Apartment | Assign to the designated apartment specialist. |
| Townhouse | Assign to the designated townhouse specialist. |
| Round Robin | Distribute eligible leads among configured agents. |
| None | Flag the lead for manual assignment review. |

## 6. Specialist-Based Assignment

### House

Routes house-related property inquiries to the designated house specialist.

### Apartment

Routes apartment-related property inquiries to the designated apartment specialist.

### Townhouse

Routes townhouse-related property inquiries to the designated townhouse specialist.

Specialist-based routing allows sales agents to manage inquiries relevant to their assigned property category.

## 7. Round Robin Assignment

The Round Robin branch distributes eligible leads among configured sales agents.

This approach supports workload distribution and reduces dependence on manual lead allocation.

The actual distribution depends on the configured agent pool and GoHighLevel assignment settings.

## 8. Manual Assignment Handling

When a lead does not satisfy the configured assignment conditions, the workflow follows the None branch.

The lead is flagged for manual review instead of being silently ignored or incorrectly routed.

This provides an exception-handling mechanism for unmatched or incomplete property preferences.

## 9. Functional Workflow Diagram

```mermaid
flowchart TD
    A[Opportunity Created] --> B[Evaluate Property Preference]
    B --> C{Determine Assignment Strategy}

    C -->|House| D[Assign House Specialist]
    C -->|Apartment| E[Assign Apartment Specialist]
    C -->|Townhouse| F[Assign Townhouse Specialist]
    C -->|Round Robin| G[Distribute Among Configured Agents]
    C -->|None| H[Flag for Manual Review]

    D --> I[Assigned Lead]
    E --> I
    F --> I
    G --> I

    I --> J[Agent Ownership Established]
    H --> K[Manual Assignment Required]
```

## 10. Ownership Management

Contact ownership supports downstream sales activities, including:

- Customer reply notifications.
- Property viewing notifications.
- Appointment cancellation notifications.
- Appointment no-show notifications.
- Completed viewing notifications.
- Post-viewing follow-up task assignment.

Establishing ownership early in the customer journey allows subsequent workflows to notify the responsible sales agent.

## 11. Workflow Dependencies

| Related Workflow | Relationship |
|---|---|
| WF-001: Lead Capture | Creates the opportunity that initiates agent assignment. |
| WF-005: Centralized Reply Handler | Uses contact ownership for reply notifications. |
| WF-006: Appointment Booking | Uses contact ownership for viewing notifications. |
| WF-007: Appointment Outcome Management | Uses contact ownership for notifications and follow-up tasks. |

## 12. Expected Outputs

- Property preference evaluated.
- Appropriate assignment branch selected.
- Eligible lead assigned to a sales agent.
- Contact ownership established.
- Unmatched leads flagged for manual review.
- Assigned agent available for downstream notifications.

## 13. Testing and Validation

Assignment testing covered the configured routing branches.

| Test Scenario | Expected Result |
|---|---|
| House Inquiry | Assigned to the designated house specialist. |
| Apartment Inquiry | Assigned to the designated apartment specialist. |
| Townhouse Inquiry | Assigned to the designated townhouse specialist. |
| Round Robin Routing | Assigned to an eligible configured agent. |
| Unmatched Conditions | Flagged for manual assignment review. |

The assignment test suite was reported as passed during implementation.

### End-to-End Validation

| Item | Observed Result |
|---|---|
| Test Contact | Olivia Havenstone Test |
| Preferred Property Type | House |
| Lead Classification | Hot |
| Assigned Sales Agent | James Wilson |
| Assignment Result | Passed |

The assigned agent subsequently received customer reply and property viewing notifications.

A post-viewing follow-up task was also assigned to the responsible agent.

## 14. Exception Handling

Potential assignment issues include:

- Missing property preference.
- Unmatched property categories.
- Inactive sales agent accounts.
- Incorrect user permissions.
- Invalid ownership configuration.
- Unavailable Round Robin agents.

CRM administrators should review flagged leads and workflow execution logs to identify assignment issues.

## 15. Maintenance Considerations

- Update specialist assignments when team responsibilities change.
- Maintain active sales agent accounts.
- Review Round Robin agent availability.
- Verify contact ownership after assignment.
- Review unmatched leads regularly.
- Retest downstream notifications after ownership changes.
- Verify user permissions before production deployment.

## 16. Business Value

- Reduces manual lead distribution.
- Supports specialist-based sales engagement.
- Establishes clear lead accountability.
- Supports balanced workload distribution.
- Enables ownership-based notifications.
- Improves consistency across sales operations.

## 17. Implementation Evidence

Supporting workflow screenshots, assignment test results, and execution logs are maintained separately within the project repository.

All publicly shared evidence must exclude private user credentials and confidential account information.
