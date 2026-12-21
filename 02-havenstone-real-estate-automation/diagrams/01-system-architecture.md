# Havenstone System Architecture

## 1. Architecture Overview

The Havenstone Real Estate CRM and Sales Automation system uses a modular, event-driven architecture built within GoHighLevel.

The system consists of seven interconnected workflows supported by centralized CRM records, custom fields, contact tags, sales pipelines, calendars, internal notifications, and task management.

The architecture combines automated administrative processes with human-led sales engagement.

## 2. High-Level System Architecture

```mermaid id="a7k2m9"
flowchart TD
    A[Prospective Property Buyer] --> B[Property Inquiry Form]

    subgraph CRM[GoHighLevel CRM]
        C[Contact Records]
        D[Custom Fields]
        E[Contact Tags]
        F[Sales Opportunities]
        G[Property Sales Pipeline]
        H[Property Viewing Calendar]
        I[Internal Notifications]
        J[Sales Tasks]
    end

    subgraph Automation[Automation Layer]
        W1[WF-001 Lead Capture]
        W2[WF-002 Lead Classification]
        W3[WF-003 Agent Assignment]
        W4[WF-004 Lead Follow-up]
        W5[WF-005 Reply Handler]
        W6[WF-006 Appointment Booking]
        W7[WF-007 Appointment Outcomes]
    end

    B --> W1
    W1 --> C
    W1 --> D
    W1 --> F

    D --> W2
    W2 --> E
    F --> W3
    W3 --> C

    E --> W4
    W4 --> K[Customer Follow-up Emails]
    K --> L[Customer Reply]
    L --> W5
    W5 --> I

    H --> W6
    W6 --> G
    W6 --> I
    W6 --> M[Confirmation and Reminder Emails]

    H --> W7
    W7 --> E
    W7 --> G
    W7 --> I
    W7 --> J

    I --> N[Assigned Sales Agent]
    J --> N
    N --> G
```

## 3. Architecture Layers

| Layer | Components | Responsibility |
|---|---|---|
| Customer Interaction | Inquiry Form, Email, Booking Calendar | Capture inquiries and facilitate customer engagement. |
| Data Management | Contacts, Custom Fields, Tags | Maintain customer information and lifecycle indicators. |
| Automation | WF-001 to WF-007 | Execute event-driven business processes. |
| Sales Management | Opportunities, Pipeline | Track sales progression and outcomes. |
| Communication | Customer Emails, Internal Notifications | Coordinate customer and agent communication. |
| Human Operations | Sales Agents, Follow-up Tasks | Support customer engagement and sales decisions. |

## 4. Workflow Dependency Architecture

```mermaid id="b8n3p1"
flowchart TD
    A[Property Inquiry Submitted] --> W1[WF-001 Lead Capture]

    W1 -->|Captured Lead Data| W2[WF-002 Lead Classification]
    W1 -->|Opportunity Created| W3[WF-003 Agent Assignment]

    W2 -->|Classification Tag Added| W4[WF-004 Lead Follow-up]

    W4 -->|Follow-up Email Reply| W5[WF-005 Reply Handler]

    W5 -->|Notify Contact Owner| S[Sales Agent]
    W3 -.->|Contact Ownership| S

    S -->|Provide Booking Link| C[Customer Books Viewing]

    C --> W6[WF-006 Appointment Booking]

    W5 -.->|Remove Active Enrollment| W4
    W6 -.->|Remove Active Enrollment| W4

    W6 -->|Appointment Lifecycle| W7[WF-007 Appointment Outcomes]

    W7 -.->|Stop Pending Reminders| W6

    W7 -->|Completed Viewing| T[Post-Viewing Task]
    T --> S

    W7 -->|Cancelled or No Show| Q[Qualified Opportunity]
    Q --> S

    S --> P[Manual Sales Progression]
```

Solid arrows represent business events or functional dependencies.

Dashed arrows represent ownership dependencies or external workflow control.

The diagrams describe logical relationships rather than direct workflow-to-workflow invocation in every case.

## 5. Customer Journey Architecture

```mermaid id="c9q4r2"
flowchart TD
    A[Property Inquiry] --> B[Lead Captured]
    B --> C[Lead Classified]
    B --> D[Agent Assigned]

    C --> E{Lead Classification}

    E -->|Hot| F[High-Priority Follow-up]
    E -->|Warm| G[Moderate Follow-up]
    E -->|Cold| H[Extended Follow-up]

    F --> I{Customer Replies?}
    G --> I
    H --> I

    I -->|No| J[Continue Eligible Follow-up]
    J --> K[Sequence Completes]

    I -->|Yes| L[Stop Automated Follow-up]
    L --> M[Notify Assigned Agent]
    M --> N[Human-Led Conversation]

    N --> O[Customer Books Property Viewing]
    O --> P[Appointment Confirmation]
    P --> Q[Scheduled Reminder]

    P --> R{Appointment Outcome}

    R -->|Cancelled| S[Return to Qualified]
    R -->|No Show| S
    R -->|Completed| T[Create Follow-up Task]

    S --> U[Agent Re-engagement]
    T --> V[Assess Purchase Interest]

    V --> W[Offer and Negotiation]
    W --> X[Under Contract]
    X --> Y[Closed Won]

    V --> Z[Long-Term Nurturing]
    W --> AA[Closed Lost]
```

This diagram illustrates a representative customer journey. Actual prospects may follow different paths depending on their actions and sales agent decisions.

## 6. CRM Data Architecture

```mermaid id="d1s5t3"
erDiagram
    CONTACT ||--o{ OPPORTUNITY : associated_with
    CONTACT ||--o{ APPOINTMENT : schedules
    CONTACT ||--o{ TASK : receives
    CONTACT ||--o{ COMMUNICATION : participates_in
    CONTACT }o--o{ TAG : classified_by
    USER o|--o{ CONTACT : owns
    USER o|--o{ TASK : assigned_to
    PIPELINE ||--o{ PIPELINE_STAGE : contains
    PIPELINE_STAGE ||--o{ OPPORTUNITY : tracks
    CALENDAR ||--o{ APPOINTMENT : manages

    CONTACT {
        string contact_name
        string email
        string phone
        string property_type
        string preferred_location
        string budget_range
        string purchase_timeline
        string financing_status
        string lead_classification
    }

    OPPORTUNITY {
        string opportunity_name
        string pipeline_stage
        string status
        decimal opportunity_value
    }

    APPOINTMENT {
        datetime appointment_time
        string appointment_status
    }

    TASK {
        string task_title
        string description
        datetime due_date
        string task_status
    }

    USER {
        string user_name
        string assigned_role
    }

    TAG {
        string tag_name
    }

    PIPELINE {
        string pipeline_name
    }

    PIPELINE_STAGE {
        string stage_name
    }

    CALENDAR {
        string calendar_name
        int duration_minutes
    }

    COMMUNICATION {
        string channel
        string direction
        datetime communication_time
    }
```

This entity relationship diagram represents conceptual CRM data relationships.

It does not represent the internal GoHighLevel database schema or API implementation.

## 7. Lead Follow-up Control Architecture

```mermaid id="e2u6v4"
flowchart TD
    A[Classification Tag Added] --> B[Select Follow-up Strategy]
    B --> C[Initial Wait]
    C --> D[Sequential Loop]

    D --> E{Contact Eligible?}

    E -->|No| J[Finish Current Iteration]
    E -->|Yes| F[Find Active Opportunity]

    F --> G{Open Opportunity in New Lead?}

    G -->|No| J
    G -->|Yes| H[Send Follow-up Email]

    H --> I[Wait Before Next Follow-up]
    I --> J

    J --> K{Iterations Remaining?}

    K -->|Yes| D
    K -->|No| L[Sequence Complete]

    M[WF-005 Customer Reply] -.-> N[Remove Active WF-004 Enrollment]
    O[WF-006 Confirmed Booking] -.-> N

    N --> P[Follow-up Terminated]
```

The follow-up architecture combines preventive eligibility checks with external workflow termination.

Eligibility failures skip communication for the current iteration, while external removal stops active workflow enrollment.

## 8. Appointment Lifecycle Architecture

```mermaid id="f3w7x5"
stateDiagram-v2
    [*] --> Confirmed

    Confirmed --> Cancelled
    Confirmed --> NoShow
    Confirmed --> Completed

    Cancelled --> Qualified
    NoShow --> Qualified

    Qualified --> Confirmed: New Booking

    Completed --> PostViewingFollowUp
    PostViewingFollowUp --> SalesAssessment

    SalesAssessment --> Negotiation
    SalesAssessment --> LongTermNurturing

    Negotiation --> UnderContract
    Negotiation --> ClosedLost

    UnderContract --> ClosedWon

    ClosedWon --> [*]
    ClosedLost --> [*]
```

The diagram represents the combined appointment and sales lifecycle.

Qualified, Negotiation, Under Contract, and closing states represent business or pipeline progression rather than native appointment status values.

## 9. Event and Action Mapping

| Business Event | Workflow | Primary Actions |
|---|---|---|
| Property inquiry submitted | WF-001 | Capture lead and create opportunity. |
| Lead qualification evaluated | WF-002 | Set classification and apply tag. |
| Opportunity created | WF-003 | Assign sales agent. |
| Classification tag added | WF-004 | Start eligible follow-up sequence. |
| Customer replies to follow-up email | WF-005 | Apply reply tag, stop follow-up, notify agent. |
| Viewing appointment confirmed | WF-006 | Update tags, stop follow-up, update opportunity, notify agent, schedule reminder. |
| Viewing cancelled | WF-007 | Stop reminders, update tags, notify agent, return opportunity to Qualified. |
| Viewing marked as No Show | WF-007 | Stop reminders, update tags, notify agent, return opportunity to Qualified. |
| Viewing completed | WF-007 | Stop reminders, update tags, notify agent, create follow-up task. |
| Sales decision made | Manual Process | Update opportunity stage and status. |

## 10. Automation Design Principles

### Modular Architecture

Each workflow has a defined business responsibility.

### Separation of Concerns

Lead capture, qualification, assignment, nurturing, reply handling, appointment booking, and appointment outcomes are managed independently.

### Event-Driven Execution

Workflow execution is initiated by relevant business events such as form submissions, opportunity creation, tag changes, customer replies, and appointment status changes.

### Reusable Logic

Sequential loops reduce repeated follow-up actions within classification branches.

### Defensive Validation

Eligibility checks and opportunity lookups help prevent inappropriate automated communication.

### Centralized Workflow Control

Reply and appointment workflows can terminate active lead follow-up enrollment.

### Human-in-the-Loop

Sales agents retain responsibility for customer conversations, purchase assessments, negotiations, contracts, and closing decisions.

### Maintainability

Consistent workflow identifiers, action names, tags, and documentation support troubleshooting and future changes.

## 11. Architecture Limitations

- The system was implemented in a demonstration environment.
- Production-scale performance has not been benchmarked.
- Multiple simultaneous appointments require additional validation.
- Repeated event handling and workflow re-entry require production-specific review.
- Contact and opportunity deduplication settings require verification before deployment.
- Email delivery depends on external service configuration.
- Agent notifications depend on valid contact ownership.
- Business-specific privacy and communication consent requirements must be reviewed.

## 12. Summary

The Havenstone architecture demonstrates a modular CRM automation solution that connects customer acquisition, lead qualification, agent assignment, automated nurturing, appointment management, and human-led sales operations.

The system prioritizes maintainability, structured customer engagement, conditional validation, and clear operational accountability.
