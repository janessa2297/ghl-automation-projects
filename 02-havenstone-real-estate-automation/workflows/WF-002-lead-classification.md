# WF-002: Lead Classification

## 1. Workflow Information

| Item | Details |
|---|---|
| Workflow ID | WF-002 |
| Workflow Name | Lead Classification |
| Platform | GoHighLevel |
| Category | Lead Qualification |
| Execution Type | Conditional Automation |
| Implementation Status | Implemented and Tested |

## 2. Business Purpose

Automatically classify property leads based on their purchase readiness and financial preparedness.

The workflow enables Havenstone Property Group to prioritize prospective buyers and deliver appropriate follow-up strategies based on their qualification results.

## 3. Entry Requirements

The workflow processes leads captured through the Havenstone Property Inquiry Form.

Required qualification data is collected during the lead capture process and stored in the contact's custom fields.

## 4. Qualification Criteria

| Custom Field | Qualification Purpose |
|---|---|
| Budget Range (AUD) | Evaluate the prospect's purchasing capacity. |
| Purchase Timeline | Determine the urgency of the purchase. |
| Financing Status | Assess financial preparedness. |

Conditional logic evaluates the configured qualification criteria and assigns the appropriate lead classification.

## 5. Lead Classification Categories

### Hot Lead

Represents a prospect with strong purchase readiness.

Typical characteristics:

- Short purchase timeline.
- Strong financial preparedness.
- High potential for immediate sales engagement.

Expected outputs:

- Lead Classification: Hot
- Tag: havenstone-hot
- Eligible for Hot Lead follow-up strategy.

### Warm Lead

Represents a prospect with developing purchase readiness.

Typical characteristics:

- Moderate purchase timeline.
- Developing financial preparedness.
- Requires additional engagement and nurturing.

Expected outputs:

- Lead Classification: Warm
- Tag: havenstone-warm
- Eligible for Warm Lead follow-up strategy.

### Cold Lead

Represents a prospect with lower immediate purchase readiness.

Typical characteristics:

- Longer purchase timeline.
- Limited immediate financial readiness.
- Requires longer-term engagement.

Expected outputs:

- Lead Classification: Cold
- Tag: havenstone-cold
- Eligible for Cold Lead follow-up strategy.

## 6. Classification Output Mapping

| Classification | Custom Field Value | Contact Tag |
|---|---|---|
| Hot | Hot | havenstone-hot |
| Warm | Warm | havenstone-warm |
| Cold | Cold | havenstone-cold |

The classification custom field and corresponding contact tag must remain consistent.

Conflicting classification tags should not remain on the contact record.

## 7. Functional Workflow Diagram

```mermaid
flowchart TD
    A[Captured Property Lead] --> B[Evaluate Qualification Criteria]
    B --> C{Determine Lead Classification}

    C -->|Hot| D[Set Classification to Hot]
    C -->|Warm| E[Set Classification to Warm]
    C -->|Cold| F[Set Classification to Cold]

    D --> G[Apply Hot Lead Tag]
    E --> H[Apply Warm Lead Tag]
    F --> I[Apply Cold Lead Tag]

    G --> J[Hot Lead Follow-up Strategy]
    H --> K[Warm Lead Follow-up Strategy]
    I --> L[Cold Lead Follow-up Strategy]
```

## 8. Downstream Follow-up Strategy

Classification results determine the follow-up schedule configured in WF-004.

| Classification | Initial Wait | Follow-up Interval |
|---|---|---|
| Hot | 2 hours | 24 hours |
| Warm | 24 hours | 48 hours |
| Cold | 3 days | 7 days |

These intervals are maintained within WF-004 rather than the classification workflow.

## 9. Workflow Dependencies

| Related Workflow | Relationship |
|---|---|
| WF-001: Lead Capture | Supplies contact information and qualification data. |
| WF-004: Automated Lead Follow-up | Uses classification tags and custom field values to determine follow-up eligibility. |

## 10. Expected Outputs

- Lead qualification criteria evaluated.
- Lead Classification custom field populated.
- Corresponding classification tag applied.
- Consistent lead segmentation.
- Appropriate follow-up strategy identified.

## 11. Testing and Validation

The workflow was tested using simulated property inquiries representing different levels of purchase readiness.

| Test Contact | Expected Classification | Result |
|---|---|---|
| James Havenstone Test | Hot | Passed |
| Emma Havenstone Test | Warm | Passed |
| Sophia Havenstone Test | Cold | Passed |
| Olivia Havenstone Test | Hot | Passed |

Testing included verification of:

- Lead Classification custom field.
- Classification tag assignment.
- Consistency between tags and custom fields.
- Downstream follow-up enrollment.

The end-to-end test using Olivia demonstrated automatic Hot Lead classification following property inquiry submission.

## 12. Troubleshooting and Lessons Learned

### Unpublished Workflow Configuration

During initial testing, expected classification tags were not applied because the workflow configuration had not been published.

Publishing the workflow resolved the initial execution issue.

### Classification Data Consistency

During subsequent follow-up testing, a test contact had inconsistent classification field and tag values.

The contact data was corrected before retesting.

These findings demonstrate the importance of verifying both workflow publication status and contact data consistency.

## 13. Maintenance Considerations

- Review qualification conditions when business requirements change.
- Maintain consistent custom field values.
- Prevent conflicting classification tags.
- Verify downstream workflow eligibility conditions.
- Retest all classification branches after configuration changes.
- Monitor workflow execution logs.

## 14. Business Value

- Standardizes lead qualification.
- Supports sales prioritization.
- Enables targeted follow-up communication.
- Reduces manual lead segmentation.
- Improves consistency across CRM processes.

## 15. Implementation Evidence

Workflow screenshots and supporting test evidence are maintained separately within the project repository.
