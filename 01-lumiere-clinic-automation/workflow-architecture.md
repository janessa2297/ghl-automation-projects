# Workflow Architecture

## 1. System Overview

The automation system integrates Facebook Messenger,
GoHighLevel CRM, workflow automation, staff coordination,
and appointment scheduling into a centralized solution.

## 2. System Architecture

```mermaid
flowchart TD
    A[Customer] --> B[Facebook Messenger]
    B --> C[GoHighLevel CRM]
    C --> D[WF-001 Facebook Inquiry Automation]
    C --> E[WF-002 Conversation Recovery]
    D --> F[Interactive Customer Menu]
    F --> G[Services and Pricing]
    F --> H[Appointment Booking]
    F --> I[Clinic Information]
    F --> J[Human Handoff]
    H --> K[GHL Calendar]
    K --> L[Booking Confirmation Email]
    K --> M[Appointment Reminders]
    J --> N[Staff Assignment and Notification]
    N --> O[Manual Customer Assistance]
    O --> P[WF-003 Human Handoff Resolution]
    P --> Q[Automation Restored]
    E --> D
```

## 3. WF-001 — Facebook Inquiry Automation

### Objective

Automate customer inquiries and guide customers
toward relevant information or appointment booking.

### Trigger

- Customer replied
- Reply channel: Facebook Messenger
- Contact does not have the human-assistance tag
- Message body does not contain the menu keyword

### Workflow Logic

```mermaid
flowchart TD
    A[Incoming Facebook Message] --> B[Welcome Message]
    B --> C{Customer Selection}
    C --> D[Services and Pricing]
    C --> E[Book Appointment]
    C --> F[Clinic Information]
    C --> G[Speak With Staff]
    C --> H[Timeout]
    D --> I{Would Like to Book?}
    I -->|Yes| E
    I -->|No| B
    E --> J[Send Booking Link]
    J -->|Start Over| B
    J -->|Speak With Staff| G
    F -->|Services and Pricing| D
    F -->|Book Appointment| E
    F -->|Speak With Staff| G
    G --> K[Add Human Assistance Tag]
    K --> L[Assign Staff]
    L --> M[Notify Assigned Staff]
    M --> N[Send Handoff Message]
    H --> O[Send Inquiry Follow-up]
```

## 4. WF-002 — Facebook Conversation Recovery

### Objective

Allow customers to restart automated conversations
when they need to return to the main menu.

### Trigger

- Customer replied through Facebook Messenger
- Message body contains the menu keyword
- Contact does not have the human-assistance tag

### Workflow Logic

```mermaid
flowchart TD
    A[Customer Sends Menu Keyword]
    A --> B{Human Assistance Active?}
    B -->|Yes| C[Do Not Enroll]
    B -->|No| D[Remove Contact from WF-001]
    D --> E[Add Contact to WF-001]
    E --> F[Display Main Menu]
```

### Design Considerations

- Prevent overlapping workflow executions.
- Remove existing workflow enrollment before restarting.
- Use distinct quick-reply labels to avoid trigger conflicts.

## 5. WF-003 — Human Handoff Resolution

### Objective

Restore automated customer interactions after
staff members complete manual customer assistance.

### Trigger

A staff member manually applies the configured
resolution tag to the contact.

### Workflow Logic

```mermaid
flowchart TD
    A[Staff Completes Customer Assistance]
    A --> B[Apply Resolution Tag]
    B --> C[Remove Contact from WF-001]
    C --> D[Remove Human Assistance Tag]
    D --> E[Remove Resolution Tag]
    E --> F[End Workflow]
    F --> G[Next Eligible Customer Message]
    G --> H[Resume Automated Inquiry]
```

## 6. Appointment Management

```mermaid
flowchart TD
    A[Customer Selects Book Appointment]
    A --> B[Open Booking Link]
    B --> C[Select Available Schedule]
    C --> D[Submit Contact Details]
    D --> E[Appointment Created]
    E --> F[Confirmation Email]
    E --> G[Configured 24-Hour Reminder]
    E --> H[Configured 2-Hour Reminder]
```

Appointment notifications are configured using
native GoHighLevel calendar functionality rather
than separate automation workflows.

## 7. Automation Design Principles

- Separation of workflow responsibilities
- Conditional trigger filtering
- Controlled workflow re-entry
- Human intervention support
- Conversation recovery
- Prevention of duplicate automation responses
- Native platform functionality where appropriate

## 8. Known Technical Limitations

- Messenger and booking contact matching was tested
  using manually aligned contact details.
- Scheduled reminder timing requires further validation.
- Email inbox deliverability requires improvement.
- Cancellation and rescheduling notifications are
  outside the current project scope.

## 9. Architecture Status

Core workflows implemented and functionally tested
in a simulated business environment.
