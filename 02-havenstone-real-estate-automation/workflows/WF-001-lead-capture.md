# WF-001: Lead Capture

## 1. Workflow Information

| Item | Details |
|---|---|
| Workflow ID | WF-001 |
| Workflow Name | Lead Capture |
| Platform | GoHighLevel |
| Category | Lead Management |
| Execution Type | Event-Driven |
| Implementation Status | Implemented and Tested |

## 2. Business Purpose

Automatically capture incoming property inquiries and establish structured CRM records for subsequent lead qualification, sales agent assignment, and customer communication.

This workflow serves as the entry point of the Havenstone real estate automation system.

## 3. Workflow Trigger

| Setting | Configuration |
|---|---|
| Trigger Type | Form Submitted |
| Form | Havenstone - Property Inquiry Form |
| Entry Event | Customer submits a property inquiry |

## 4. Input Data

The property inquiry form collects:

- First Name
- Last Name
- Email Address
- Phone Number
- Preferred Property Type
- Preferred Location
- Budget Range (AUD)
- Purchase Timeline
- Financing Status
- Additional Requirements

GoHighLevel stores the submitted information in the contact record and associated custom fields.

## 5. Functional Actions

| Action | Purpose |
|---|---|
| Contact Data Capture | Store customer information and property requirements. |
| Lead Identification | Apply the havenstone-lead tag. |
| Opportunity Creation | Establish a property sales opportunity. |
| Inquiry Acknowledgment | Send a confirmation email to the prospect. |

## 6. Opportunity Configuration

| Setting | Value |
|---|---|
| Pipeline | Havenstone - Property Sales Pipeline |
| Initial Stage | New Lead |
| Initial Status | Open |
| Opportunity Naming | Contact Name - Property Inquiry |

The opportunity provides a centralized record for tracking the prospect throughout the sales lifecycle.

## 7. Customer Communication

**Email Subject:** Thank You for Your Property Inquiry!

The acknowledgment email confirms that the property inquiry has been received and establishes the initial communication between Havenstone and the prospective buyer.

## 8. Functional Workflow Diagram

```mermaid
flowchart TD
    A[Customer Submits Property Inquiry] --> B[Capture Contact Information]
    B --> C[Store Property Requirements]
    C --> D[Identify Havenstone Lead]
    D --> E[Create Sales Opportunity]
    E --> F[Send Inquiry Acknowledgment]
    F --> G[Lead Capture Complete]
```

## 9. Workflow Dependencies

| Related Workflow | Relationship |
|---|---|
| WF-002: Lead Classification | Uses captured property requirements for qualification. |
| WF-003: Sales Agent Assignment | Uses opportunity creation and property preferences for routing. |
| WF-004: Automated Lead Follow-up | Uses classification results to determine follow-up strategy. |

## 10. Expected Outputs

- Contact record available in the CRM.
- Property requirements stored in custom fields.
- Havenstone lead tag applied.
- Sales opportunity created in the New Lead stage.
- Inquiry acknowledgment email sent.
- Lead data available for downstream automation.

## 11. Testing and Validation

| Test Scenario | Expected Result |
|---|---|
| Valid Form Submission | Contact information captured successfully. |
| Custom Field Mapping | Property requirements stored correctly. |
| Lead Tagging | Havenstone lead tag applied. |
| Opportunity Creation | Opportunity appears in the designated pipeline. |
| Initial Pipeline Stage | Opportunity enters the New Lead stage. |
| Acknowledgment Email | Customer receives inquiry confirmation. |

Lead capture was demonstrated during individual workflow testing and the end-to-end sales journey using simulated customer records.

## 12. Error Prevention and Maintenance

- Maintain required fields on the inquiry form.
- Review contact deduplication settings.
- Review opportunity duplication settings.
- Verify custom field mappings after form modifications.
- Monitor workflow execution logs.
- Verify email sender configuration before production deployment.

## 13. Business Value

- Reduces manual data entry.
- Centralizes property inquiry information.
- Establishes consistent lead intake.
- Provides immediate customer acknowledgment.
- Supports downstream sales automation.

## 14. Implementation Evidence

Workflow screenshots and test evidence are maintained separately within the project repository.

All publicly shared evidence must exclude personal information, account identifiers, and confidential configuration details.
