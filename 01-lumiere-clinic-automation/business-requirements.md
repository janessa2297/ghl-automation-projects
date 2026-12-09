# Business Requirements Document (BRD)

## 1. Project Information

| Field | Details |
|---|---|
| Project Name | Lumiere Beauty Clinic Automation |
| Industry | Aesthetic and Beauty |
| Platform | GoHighLevel |
| Project Type | Simulated Business Implementation |
| Role | Automation Specialist and QA Engineer |
| Version | 1.0 |

## 2. Business Background

Lumiere Beauty Clinic is a fictional aesthetic and
beauty clinic that relies on manual customer inquiries,
appointment scheduling, and staff coordination.

The business receives inquiries through Facebook
Messenger, including questions about treatments,
pricing, operating hours, and appointment availability.

## 3. Client Discovery

The following business information was established
during a simulated client discovery session.

| Business Information | Details |
|---|---|
| Number of Branches | 1 |
| Receptionists | 2 |
| Aestheticians | 3 |
| Doctors | 1 |
| Daily Customer Inquiries | 30–50 |
| Daily Appointments | 10–15 |
| Average Response Time | 1–3 hours |
| Estimated No-Show Rate | 20% |

These figures are fictional discovery assumptions,
not actual client performance data.

## 4. Current Business Process (As-Is)

1. Customer sends an inquiry through Facebook Messenger.
2. Receptionist manually reviews the message.
3. Receptionist answers questions about services.
4. Customer requests an appointment.
5. Receptionist manually checks availability.
6. Appointment details are recorded manually.
7. Staff manually sends appointment reminders.
8. Customer attends or misses the appointment.

### Identified Pain Points

- Delayed customer responses
- Repetitive administrative tasks
- Missed inquiries outside business hours
- Manual appointment scheduling
- Scattered customer information
- Forgotten appointment reminders
- Limited visibility into customer interactions

## 5. Proposed Business Process (To-Be)

1. Customer sends a Facebook Messenger inquiry.
2. Automation provides an interactive welcome menu.
3. Customer selects the required information.
4. Automation responds based on the selected option.
5. Customer receives an online booking link.
6. Customer selects an available appointment.
7. GoHighLevel creates the appointment.
8. Customer receives a confirmation email.
9. Configured reminders are scheduled before the appointment.
10. Staff handles inquiries requiring human assistance.

## 6. Business Objectives

- Improve customer response time.
- Reduce repetitive manual communication.
- Provide customer self-service options.
- Simplify appointment scheduling.
- Centralize customer interactions.
- Improve coordination between staff and automation.
- Reduce the risk of missed appointments.

## 7. Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-001 | Automatically respond to Facebook inquiries | High |
| FR-002 | Display an interactive customer menu | High |
| FR-003 | Provide services and pricing information | High |
| FR-004 | Provide clinic information | High |
| FR-005 | Provide an online appointment booking link | High |
| FR-006 | Allow customers to request human assistance | High |
| FR-007 | Assign contacts to designated staff | High |
| FR-008 | Notify staff of assistance requests | High |
| FR-009 | Prevent automated inquiry responses during human assistance | High |
| FR-010 | Restore automation after staff resolution | High |
| FR-011 | Allow customers to restart the main menu | High |
| FR-012 | Send a follow-up after customer inactivity | Medium |
| FR-013 | Allow customers to book available appointments | High |
| FR-014 | Send appointment confirmation emails | High |
| FR-015 | Configure reminders 24 hours and 2 hours before appointments | Medium |

## 8. Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-001 | Automation should be available outside clinic operating hours |
| NFR-002 | Customer messages should be clear and easy to understand |
| NFR-003 | Workflows should minimize duplicate responses |
| NFR-004 | Staff should retain control over manual customer assistance |
| NFR-005 | Workflow configurations should be maintainable |
| NFR-006 | Customer information should be handled securely |
| NFR-007 | Automation should be functionally tested before deployment |

## 9. Project Scope

### In Scope

- Facebook Messenger integration
- Customer inquiry automation
- Interactive customer navigation
- Conversation recovery
- Human handoff automation
- Staff assignment and notifications
- Human handoff resolution
- CRM contact management
- Online consultation booking
- Appointment confirmation emails
- Appointment reminder configuration

### Out of Scope

- Payment processing
- Instagram automation
- Voice AI integration
- Medical diagnosis and treatment recommendations
- Advanced business analytics
- Cancellation and rescheduling notifications
- Production deployment

## 10. Business Rules

| ID | Business Rule |
|---|---|
| BR-001 | Clinic operates Monday to Saturday, 10 AM to 7 PM |
| BR-002 | Beauty consultation is free of charge |
| BR-003 | Consultation duration is 15 minutes |
| BR-004 | Only one appointment is allowed per available calendar slot |
| BR-005 | Appointments require at least 2 hours of advance notice |
| BR-006 | Customers may book up to 30 days in advance |
| BR-007 | Automated inquiry responses must be suppressed during human assistance |
| BR-008 | Staff must explicitly resolve human assistance before automation resumes |
| BR-009 | Eligible customers may restart automation using the menu keyword |
| BR-010 | Appointment reminders are configured for 24 hours and 2 hours before the appointment |

## 11. Acceptance Criteria

| ID | Acceptance Criteria |
|---|---|
| AC-001 | Customer receives an automated welcome message |
| AC-002 | Customer can navigate the interactive menu |
| AC-003 | Customer receives relevant service and clinic information |
| AC-004 | Customer can access the appointment booking page |
| AC-005 | Staff receives a notification when assistance is requested |
| AC-006 | Automated inquiry responses are suppressed during human assistance |
| AC-007 | Automation resumes after staff resolution and a new eligible message |
| AC-008 | Menu recovery does not produce duplicate welcome messages in tested scenarios |
| AC-009 | Booked appointments appear in the GHL calendar |
| AC-010 | Customer receives a booking confirmation email |
| AC-011 | Reminder emails are delivered at the configured scheduled times |

## 12. Proposed Success Metrics

| Metric | Proposed Target |
|---|---|
| Automated Inquiry Response Time | Under 1 minute |
| Manual Administrative Workload | Reduced |
| Appointment Booking Conversion | Improved |
| Appointment No-Show Rate | Reduced |
| Duplicate Automation Responses | Zero in defined test scenarios |

These metrics are proposed evaluation targets.
Actual business improvements have not been measured.

## 13. Risks and Limitations

- Dependency on Facebook and GoHighLevel availability
- Email deliverability and spam filtering
- Potential contact duplication when customer details do not match
- Scheduled reminder timing requires further validation
- Staff must correctly apply the resolution tag
- Production privacy and security controls require further assessment

## 14. Project Deliverables

- Business Requirements Document
- Project Case Study
- Workflow Architecture Documentation
- Three GoHighLevel Automation Workflows
- Appointment Calendar Configuration
- Testing and Defect Documentation
- Implementation Screenshots

## 15. Project Status

Core implementation completed for portfolio demonstration.

Formal client approval, production deployment, and
live business performance measurement have not
been conducted.
