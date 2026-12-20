# WF-004: Automated Lead Follow-up

## 1. Workflow Information

| Item | Details |
|---|---|
| Workflow ID | WF-004 |
| Workflow Name | Automated Lead Follow-up |
| Platform | GoHighLevel |
| Category | Lead Nurturing |
| Execution Type | Event-Driven, Conditional, and Iterative |
| Implementation Status | Implemented and Tested |

## 2. Business Purpose

Automatically engage prospective property buyers through classification-based email follow-ups while preventing unnecessary communication with ineligible leads.

The workflow uses reusable loop-based logic to reduce repetitive automation actions and improve maintainability.

## 3. Workflow Triggers

| Trigger Type | Tag Added |
|---|---|
| Contact Tag | havenstone-hot |
| Contact Tag | havenstone-warm |
| Contact Tag | havenstone-cold |

Any of these classification tags can initiate the workflow.

## 4. Determine Follow-up Strategy

The workflow evaluates the Lead Classification custom field to determine the appropriate follow-up branch.

| Branch | Strategy |
|---|---|
| Hot | High-priority sales follow-up |
| Warm | Moderate-frequency nurturing |
| Cold | Extended nurturing |
| None | End workflow without sending follow-up emails |

## 5. Follow-up Schedule

The intended business schedule is:

| Classification | Initial Wait | Follow-up Interval | Maximum Emails |
|---|---|---|---|
| Hot | 2 hours | 24 hours | 2 |
| Warm | 24 hours | 48 hours | 2 |
| Cold | 3 days | 7 days | 2 |

Shortened intervals were used during functional testing.

Final production intervals should be verified against the published workflow configuration before deployment.

## 6. Loop Configuration

Each classification branch uses a sequential loop to execute follow-up actions.

| Setting | Configuration |
|---|---|
| Loop Type | Range-based iteration |
| Start Value | 1 |
| End Value | 2 |
| Parallel Execution | Disabled |
| Maximum Iterations | 2 |

Sequential execution ensures that each iteration completes its configured actions and waiting period before the next iteration begins.

## 7. Follow-up Eligibility Validation

Before sending an email, each iteration evaluates whether the contact remains eligible for automated follow-up.

Eligibility checks include:

- Lead Classification matches the current branch.
- Corresponding classification tag is present.
- Customer reply exclusion conditions are satisfied.
- Contact remains eligible under configured workflow conditions.

Ineligible contacts skip the email actions for the current iteration.

External workflow removal is handled separately when a qualifying reply or appointment booking occurs.

## 8. Opportunity Lookup

**Action:** Find Active Havenstone Opportunity

| Setting | Configuration |
|---|---|
| Pipeline | Havenstone - Property Sales Pipeline |
| Opportunity Status | Open |
| Opportunity Selection | Most recent matching opportunity |

### Opportunity Found

Proceed to opportunity stage validation.

### Opportunity Not Found

Do not send a follow-up email during the current iteration.

This prevents automated sales communication when no matching active opportunity is available.

## 9. Opportunity Stage Validation

The workflow validates the stage of the identified opportunity.

| Opportunity Stage | Follow-up Eligibility |
|---|---|
| New Lead | Eligible |
| Other Pipeline Stages | Not eligible |

Only eligible opportunities proceed to the follow-up email action.

This prevents the workflow from sending initial sales follow-ups to prospects who have already progressed beyond the intended stage.

## 10. Follow-up Email Execution

Each eligible iteration performs the following actions:

1. Send the classification-specific follow-up email.
2. Wait for the configured follow-up interval.
3. Continue to the next iteration if available.

The eligibility and opportunity checks are repeated before subsequent emails.

## 11. Functional Workflow Diagram

```mermaid
flowchart TD
    A[Classification Tag Added] --> B{Determine Follow-up Strategy}

    B -->|Hot| C[Hot Initial Wait]
    B -->|Warm| D[Warm Initial Wait]
    B -->|Cold| E[Cold Initial Wait]
    B -->|None| Z[End Workflow]

    C --> F[Sequential Loop: 1 to 2]
    D --> F
    E --> F

    F --> G{Check Follow-up Eligibility}

    G -->|Eligible| H[Find Active Havenstone Opportunity]
    G -->|Not Eligible| M[Finish Current Iteration]

    H --> I{Opportunity Found?}

    I -->|Yes| J{Stage is New Lead?}
    I -->|No| M

    J -->|Yes| K[Send Classification-Specific Email]
    J -->|No| M

    K --> L[Wait Before Next Follow-up]
    L --> M

    M --> N{More Iterations?}

    N -->|Yes| F
    N -->|No| Z
```

The diagram consolidates the three classification branches into a shared conceptual loop for readability. The implemented workflow maintains separate branch-specific loops.

## 12. External Workflow Termination

WF-004 integrates with separate workflows responsible for stopping automated follow-up communication.

| Event | Responsible Workflow | Action |
|---|---|---|
| Customer replies to follow-up email | WF-005 | Remove contact from WF-004 |
| Confirmed property viewing booking | WF-006 | Remove contact from WF-004 |

This separation centralizes event handling and avoids duplicating reply and appointment detection logic across classification branches.

## 13. Workflow Dependencies

| Related Workflow | Relationship |
|---|---|
| WF-001: Lead Capture | Establishes contact and opportunity records. |
| WF-002: Lead Classification | Supplies classification values and trigger tags. |
| WF-003: Sales Agent Assignment | Establishes sales agent ownership. |
| WF-005: Centralized Reply Handler | Stops follow-ups after qualifying customer replies. |
| WF-006: Appointment Booking | Stops follow-ups after confirmed viewing bookings. |

## 14. Testing and Validation

| Test ID | Scenario | Observed Result | Status |
|---|---|---|---|
| FU-001 | Hot lead enrollment | Correct follow-up branch selected | Passed |
| FU-002 | Warm lead enrollment | Correct branch selected after data correction | Passed |
| FU-003 | Cold lead enrollment | Correct follow-up branch selected | Passed |
| FU-004 | Hot lead replies during waiting period | Removed from workflow | Passed |
| FU-005 | Warm lead replies during waiting period | Removed before second email | Passed |
| FU-006 | Cold lead does not reply | Two sequential emails received | Passed |
| FU-007 | Sequential loop execution | Iterations executed separately after correction | Passed |
| FU-008 | End-to-end lead enrollment | Automatically enrolled after classification | Passed |

### Test Contacts

- James Havenstone Test — Hot Lead
- Emma Havenstone Test — Warm Lead
- Sophia Havenstone Test — Cold Lead
- Olivia Havenstone Test — End-to-End Validation

## 15. Troubleshooting and Lessons Learned

### Issue 1: Parallel Loop Execution

Observed behavior:

Two Warm Lead follow-up emails were initially sent without the intended sequential delay.

Root cause:

Parallel loop execution was enabled.

Resolution:

- Disabled parallel execution.
- Configured sequential loop processing.
- Repeated the Warm Lead test.

Validation:

The first follow-up email was received, and the customer reply triggered workflow removal before the second iteration.

### Issue 2: Classification Data Mismatch

Observed behavior:

A test contact had a Warm Lead tag but a Hot Lead Classification custom field value.

Resolution:

Corrected the classification data and repeated the test.

Lesson learned:

Workflow eligibility depends on consistent custom field values and contact tags.

### Issue 3: Temporary Testing Intervals

Observed behavior:

A shortened three-minute Hot Lead follow-up interval remained active during end-to-end testing.

Resolution requirement:

Restore and verify the intended business follow-up interval after functional testing.

Lesson learned:

Temporary testing configurations must be reviewed before final publication or production deployment.

## 16. Workflow Optimization

The original follow-up design involved repeated email, wait, and validation actions.

The optimized design uses sequential loops within each classification branch.

Benefits include:

- Reduced duplication of workflow actions.
- Reusable eligibility validation.
- Easier follow-up sequence maintenance.
- Configurable iteration limits.
- Consistent opportunity validation.
- Centralized external termination logic.
- Improved workflow readability.

## 17. Maintenance Considerations

- Verify sequential execution remains enabled by keeping parallel execution disabled.
- Review classification field and tag consistency.
- Verify final follow-up intervals.
- Maintain opportunity lookup filters.
- Review eligible pipeline stages.
- Test reply-based workflow removal.
- Test appointment-based workflow removal.
- Review communication consent and unsubscribe handling before production deployment.
- Monitor execution logs and email delivery results.

## 18. Business Value

- Automates repetitive lead nurturing activities.
- Supports classification-based customer engagement.
- Reduces unnecessary automated communication.
- Helps prevent follow-ups to ineligible opportunities.
- Reduces manual workflow maintenance.
- Supports scalable and structured sales operations.

## 19. Implementation Evidence

Supporting evidence includes workflow configuration screenshots, execution logs, test email receipts, and external workflow removal records.

All publicly shared evidence must exclude personal contact information and confidential account details.
