# CRM Configuration Documentation

## 1. Configuration Overview

The Havenstone CRM was configured in GoHighLevel to support residential property inquiries, lead qualification, sales agent assignment, property viewing appointments, and opportunity management.

The CRM configuration serves as the foundation for seven interconnected automation workflows.

## 2. Business Configuration

| Configuration | Details |
|---|---|
| Business | Havenstone Property Group |
| Industry | Real Estate |
| Target Market | Australia |
| CRM Platform | GoHighLevel |
| Environment | Demonstration / Sandbox |
| Target Business Currency | AUD |

## 3. Property Inquiry Form

**Form Name:** Havenstone - Property Inquiry Form

The form collects contact information and property purchase requirements.

| Field | Field Type | Required |
|---|---|---|
| First Name | Text | Yes |
| Last Name | Text | Yes |
| Email | Email | Yes |
| Phone | Phone | Yes |
| Preferred Property Type | Dropdown | Yes |
| Preferred Location | Text | Yes |
| Budget Range (AUD) | Dropdown | Yes |
| Purchase Timeline | Dropdown | Yes |
| Financing Status | Dropdown | Yes |
| Additional Requirements | Long Text | No |

Form submissions provide the data required for lead capture, qualification, and sales agent assignment.

## 4. Custom Fields

| Custom Field | Purpose |
|---|---|
| Preferred Property Type | Identify the prospect's property preference. |
| Preferred Location | Record the preferred property location. |
| Budget Range (AUD) | Record the estimated purchase budget. |
| Purchase Timeline | Determine purchase readiness. |
| Financing Status | Identify financial preparedness. |
| Additional Requirements | Capture additional buyer preferences. |
| Lead Classification | Store the Hot, Warm, or Cold classification. |

## 5. Contact Tag Management

### Lead Tags

| Tag | Purpose |
|---|---|
| havenstone-lead | Identify Havenstone property leads. |
| havenstone-hot | Identify high-priority prospects. |
| havenstone-warm | Identify developing prospects. |
| havenstone-cold | Identify lower-readiness prospects. |
| havenstone-replied | Identify prospects who responded to automated follow-ups. |

### Appointment Tags

| Tag | Purpose |
|---|---|
| havenstone-viewing-booked | Identify confirmed property viewing appointments. |
| havenstone-viewing-cancelled | Identify cancelled property viewings. |
| havenstone-viewing-no-show | Identify missed property viewings. |
| havenstone-viewing-completed | Identify completed property viewings. |

### Tag Management Principles

- Lead classification tags must remain consistent with the Lead Classification custom field.
- Reply tags prevent unnecessary automated follow-up communication.
- New appointment bookings clear previous appointment outcome tags.
- Appointment outcome workflows remove the active viewing-booked tag.
- Tags provide segmentation and workflow eligibility controls.

## 6. Sales Pipeline Configuration

**Pipeline Name:** Havenstone - Property Sales Pipeline

| Stage | Purpose |
|---|---|
| New Lead | Newly captured property inquiries. |
| Qualified | Prospects eligible for further sales engagement. |
| Consultation Booked | Prospects with scheduled consultations. |
| Property Viewing | Prospects with property viewing appointments or ongoing viewing-related engagement. |
| Offer / Negotiation | Prospects discussing offers and purchase terms. |
| Under Contract | Opportunities progressing through contractual arrangements. |
| Long-Term Nurturing | Prospects requiring extended sales engagement. |
| Closed Won | Successfully completed sales. |
| Closed Lost | Unsuccessful or discontinued sales opportunities. |

### Opportunity Status Management

| Status | Description |
|---|---|
| Open | Active sales opportunity. |
| Won | Successfully completed sale. |
| Lost | Unsuccessful sales opportunity. |

Pipeline stages represent sales progression, while opportunity statuses represent the overall outcome.

### Pipeline Management Rules

- New inquiries enter the sales pipeline through lead capture automation.
- Confirmed property viewing appointments move eligible opportunities to Property Viewing.
- Cancelled or missed viewings return eligible opportunities to Qualified.
- Completed viewings generate follow-up tasks for sales agents.
- Sales agents manually evaluate and manage negotiation, contract, and closing stages.

## 7. User and Agent Configuration

The CRM supports property-based sales agent assignment.

| Assignment Category | Responsibility |
|---|---|
| House Specialist | Manage house-related property inquiries. |
| Apartment Specialist | Manage apartment-related property inquiries. |
| Townhouse Specialist | Manage townhouse-related property inquiries. |
| Round Robin | Distribute eligible fallback inquiries. |
| Manual Review | Handle inquiries requiring assignment review. |

James Wilson was used as an assigned sales agent during end-to-end testing.

Contact ownership supports internal notifications, lead accountability, and post-viewing task assignment.

## 8. Calendar Configuration

| Setting | Configuration |
|---|---|
| Calendar Name | Havenstone - Property Viewing |
| Appointment Duration | 30 minutes |
| Available Days | Monday to Saturday |
| Configured Availability | 10:00 AM - 7:00 PM |
| Calendar Team Member | Janessa |
| Booking Slug | havenstone-property-viewing |
| Appointment Reminder | 1 hour before appointment |

### Calendar Functions

- Customer self-service appointment booking.
- Availability-based appointment scheduling.
- Appointment confirmation.
- Scheduled appointment reminders.
- Cancellation and no-show management.
- Completed appointment processing.

## 9. Communication Configuration

### Customer Communications

- Property inquiry acknowledgment.
- Hot lead follow-up emails.
- Warm lead follow-up emails.
- Cold lead follow-up emails.
- Property viewing confirmation.
- Property viewing reminder.

### Internal Notifications

- Customer reply notification.
- New property viewing notification.
- Appointment cancellation notification.
- Appointment no-show notification.
- Completed property viewing notification.

## 10. Task Management

Completed property viewings trigger a post-viewing follow-up task.

**Task Title:** Follow Up After Property Viewing

**Task Objective:**

Contact the client to collect property viewing feedback, assess purchase interest, discuss next steps, and update the opportunity stage.

The task supports human-led sales engagement after automated appointment processing.

## 11. Configuration Dependencies

- Lead classification depends on accurate form data.
- Agent assignment depends on configured users and routing rules.
- Follow-up automation depends on classification, tags, and opportunity eligibility.
- Appointment automation depends on calendar configuration.
- Internal notifications depend on valid contact ownership and user settings.
- Email communication depends on the configured email delivery service.

## 12. Production Readiness Considerations

Before deployment to a live business:

- Verify business currency and timezone.
- Configure actual sales agent accounts.
- Validate agent permissions and availability.
- Verify sender identity and email deliverability.
- Review calendar notification settings.
- Confirm production follow-up intervals.
- Review data privacy and communication consent requirements.
- Remove demonstration records and test data.

## 13. Summary

The CRM configuration provides a structured foundation for automated lead management, customer communication, appointment processing, and sales pipeline tracking.

It combines automated business processes with human-led sales activities to support the complete real estate customer journey.
