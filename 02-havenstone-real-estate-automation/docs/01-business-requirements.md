# Business Requirements Document (BRD)

## 1. Project Information

| Item | Details |
|---|---|
| Project Name | Havenstone Real Estate CRM & Sales Automation |
| Business Name | Havenstone Property Group |
| Industry | Real Estate |
| Target Market | Australia |
| Platform | GoHighLevel |
| Project Type | Independent Portfolio Demonstration |
| Implemented By | Janessa Balontong |
| Version | 1.0 |

## 2. Business Background

Havenstone Property Group is a simulated real estate business that assists prospective buyers in finding residential properties based on their preferences, budget, financing status, and purchase timeline.

The business requires a centralized CRM system to manage property inquiries, qualify prospects, distribute leads, coordinate property viewings, and track sales opportunities.

## 3. Business Problems

The project addresses the following simulated business challenges:

- Manual processing of property inquiries.
- Inconsistent lead qualification.
- Delays in assigning leads to sales agents.
- Missed or inconsistent follow-up communication.
- Continued automated messages after a prospect responds.
- Manual appointment coordination.
- Missed appointments and inconsistent outcome tracking.
- Limited visibility into the sales pipeline.

## 4. Business Objectives

- Centralize customer and opportunity records.
- Automate lead capture and classification.
- Assign leads to appropriate sales agents.
- Deliver timely and relevant follow-up communication.
- Prevent unnecessary automated messages.
- Enable customer self-service appointment booking.
- Automate appointment confirmations and reminders.
- Create actionable tasks for sales agents.
- Maintain visibility throughout the sales lifecycle.

## 5. Stakeholders

| Stakeholder | Responsibility |
|---|---|
| Business Owner | Monitor business performance and sales activity. |
| CRM Administrator | Configure and maintain CRM automation. |
| Sales Manager | Oversee lead distribution and pipeline progression. |
| Sales Agent | Engage prospects and manage sales opportunities. |
| Prospective Buyer | Submit inquiries and schedule property viewings. |

## 6. Functional Requirements

| ID | Requirement |
|---|---|
| FR-001 | Capture property inquiries through an online form. |
| FR-002 | Create or update contact records. |
| FR-003 | Store property preferences and purchase requirements. |
| FR-004 | Create sales opportunities in the designated pipeline. |
| FR-005 | Classify leads as Hot, Warm, or Cold. |
| FR-006 | Assign leads according to property preferences. |
| FR-007 | Support fallback agent assignment. |
| FR-008 | Send classification-based follow-up emails. |
| FR-009 | Validate lead eligibility before sending follow-ups. |
| FR-010 | Detect replies to automated follow-up emails. |
| FR-011 | Stop automated follow-ups after a customer reply. |
| FR-012 | Notify assigned sales agents of customer replies. |
| FR-013 | Allow prospects to book property viewings. |
| FR-014 | Send appointment confirmation emails. |
| FR-015 | Schedule appointment reminders. |
| FR-016 | Update opportunities after appointment booking. |
| FR-017 | Handle appointment cancellations. |
| FR-018 | Handle appointment no-shows. |
| FR-019 | Handle completed property viewings. |
| FR-020 | Create post-viewing follow-up tasks. |
| FR-021 | Support manual sales pipeline progression. |
| FR-022 | Track successful and unsuccessful sales outcomes. |

## 7. Business Rules

### Lead Management

- Leads must be classified according to configured qualification criteria.
- Sales agent assignment must consider the preferred property type.
- Unmatched property preferences must follow the configured fallback process.
- Lead classification must determine the follow-up strategy.

### Follow-up Management

- Follow-up emails must execute sequentially.
- Lead eligibility must be checked before each follow-up.
- Automated follow-ups must stop when a prospect replies or books a property viewing.
- Ineligible or closed opportunities must not receive further automated sales follow-ups.

### Appointment Management

- Prospects must be able to select available calendar slots.
- Confirmed appointments must trigger confirmation and reminder automation.
- Cancelled and no-show appointments must stop pending viewing reminders.
- Eligible cancelled and no-show opportunities must return to the Qualified stage.
- Completed viewings must generate a follow-up task for the assigned sales agent.

### Sales Management

- Sales agents are responsible for evaluating customer interest after property viewings.
- Negotiation, contract progression, and final sales decisions require human involvement.
- Successful sales must be recorded with Won status.
- Unsuccessful sales must be recorded with Lost status.

## 8. Non-Functional Requirements

- Maintain consistent naming conventions.
- Use reusable and maintainable workflow logic.
- Minimize duplicate records and redundant automation.
- Provide traceability through workflow execution logs.
- Protect personal and confidential information.
- Support future workflow modifications and expansion.

## 9. Project Scope

### In Scope

- CRM configuration
- Property inquiry forms
- Custom fields and tags
- Sales pipeline configuration
- Lead classification
- Sales agent assignment
- Email follow-up automation
- Reply handling
- Calendar and appointment management
- Internal notifications
- Automated task creation
- Workflow testing
- Technical documentation

### Out of Scope

- Live property listing integrations
- Payment processing
- Mortgage application processing
- Legal contract generation
- Automated property valuation
- Live advertising campaigns
- Production client deployment

## 10. Acceptance Criteria

The solution is considered functionally acceptable when:

- Property inquiries create the expected CRM records.
- Leads receive the correct classification and assignment.
- Follow-up emails execute according to configured rules.
- Customer replies trigger the centralized reply handler.
- Appointment booking triggers confirmation and pipeline updates.
- Appointment outcomes trigger the appropriate actions.
- Completed viewings generate follow-up tasks.
- Sales opportunities can progress to their final outcomes.
- Workflow execution logs provide traceable test evidence.

## 11. Assumptions and Constraints

- Havenstone Property Group is a simulated business.
- Test contacts and opportunity values are used for demonstration.
- Calendar availability depends on configured team schedules.
- Email delivery depends on the connected email service.
- Production deployment requires client-specific configuration and validation.
- Currency, timezone, permissions, and sender settings must match actual business requirements.

## 12. Deliverables

- Configured GoHighLevel CRM
- Property inquiry form
- Property sales pipeline
- Property viewing calendar
- Seven automation workflows
- Workflow documentation
- Automation architecture diagrams
- QA test records
- Portfolio case study
