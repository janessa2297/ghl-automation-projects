# Project 01 — Lumiere Beauty Clinic Automation

## Project Overview

An end-to-end customer inquiry and appointment booking automation system built using GoHighLevel for a simulated aesthetic and beauty clinic.

The project focuses on improving customer engagement, reducing repetitive administrative tasks, and simplifying the appointment booking process.

## Business Background

Lumiere Beauty Clinic is a fictional aesthetic and beauty clinic that receives customer inquiries through Facebook Messenger.

The simulated business relies on manual customer communication, appointment scheduling, and staff coordination.

## Business Challenges

- Delayed responses to customer inquiries
- Repetitive questions about services and pricing
- Missed inquiries outside business hours
- Manual appointment scheduling
- Limited visibility into customer conversations
- Forgotten appointment reminders
- Difficulty managing customer requests that require human assistance

## Proposed Solution

A centralized automation system using GoHighLevel that connects Facebook Messenger, CRM contact management, workflow automation, and online appointment scheduling.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| GoHighLevel | CRM and workflow automation |
| Facebook Messenger | Customer communication |
| LeadConnector | Integration and appointment booking |
| GHL Calendar | Appointment scheduling |
| GHL Email Service | Confirmation and reminder notifications |

## Core Features

### 1. Automated Customer Inquiry

- Automated welcome messages
- Interactive quick-reply menu
- Services and pricing information
- Clinic information
- Appointment booking links

### 2. Conversation Recovery

- Menu keyword detection
- Workflow restart mechanism
- Recovery from interrupted conversations
- Prevention of conflicting workflow executions

### 3. Human Handoff

- Human assistance tagging
- Automatic staff assignment
- Internal staff notifications
- Automated handoff acknowledgment
- Prevention of automated replies during human assistance

### 4. Human Handoff Resolution

- Staff-initiated resolution
- Removal from the previous inquiry workflow
- Assistance tag removal
- Restoration of automated customer interactions

### 5. Appointment Management

- Online consultation booking
- Calendar availability configuration
- Appointment confirmation emails
- 24-hour and 2-hour reminder configuration

## Workflow Architecture

| Workflow | Name | Purpose |
|---|---|---|
| WF-001 | Facebook Inquiry Automation | Handles customer inquiries and navigation |
| WF-002 | Facebook Conversation Recovery | Restarts interrupted conversations |
| WF-003 | Human Handoff Resolution | Restores automation after staff assistance |

## Quality Assurance

The implementation was tested using realistic customer scenarios, including positive and negative test cases.

Key issues investigated and resolved:

- Duplicate welcome messages caused by overlapping workflow triggers
- Active workflow enrollment preventing automation restart
- Contact matching between Messenger and calendar bookings using matching contact details
- Email notification configuration and delivery issues

## Testing Results

| Test Scenario | Status |
|---|---|
| Automated welcome message | Passed |
| Interactive menu navigation | Passed |
| Conversation recovery | Passed |
| Duplicate message prevention | Passed |
| Human handoff | Passed |
| Staff notification | Passed |
| Automation restoration | Passed |
| Online appointment booking | Passed |
| Booking confirmation email delivery | Passed |
| Reminder test email delivery | Passed |
| Scheduled reminder timing | Pending validation |

## Expected Business Benefits

- Faster customer inquiry responses
- Reduced repetitive administrative tasks
- Improved customer booking experience
- Better coordination between automation and staff
- Reduced risk of missed appointments
- Centralized customer communication

These are intended business benefits and have not been measured in a live client environment.

## Known Limitations

- Scheduled reminder timing requires further validation.
- Email inbox deliverability requires improvement.
- Automatic contact matching for new Messenger leads requires further refinement.
- Cancellation and rescheduling notifications are outside the current project scope.

## Project Status

Core implementation completed and functionally tested for demonstration purposes.

## Disclaimer

This project is a simulated business implementation developed for professional portfolio and educational purposes. It does not represent an actual client engagement or live clinical service.
