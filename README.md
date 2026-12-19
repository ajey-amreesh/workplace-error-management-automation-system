# Workplace Error Management Automation System

### AI-Powered Error Logging, Tracking & Resolution | n8n · AI Agents · Telegram · Google Sheets

A modular AI-powered workplace error management system designed to help professionals record, organise, investigate, track, and resolve operational errors through conversational AI and structured automation workflows.

The system combines dedicated error-management workflows, AI-assisted solution generation, duplicate detection, contextual record retrieval, pending-action handling, and Telegram-based interaction to manage the complete error lifecycle.

---

## Project Documentation

The complete project is documented in two separate volumes, covering the underlying workflow architecture, functional testing, and Telegram AI Agent implementation.

### Volume 1 — Functional Testing & Workflow Validation

Documents the individual workflow components and their testing, including error creation, duplicate detection, advanced search, updates, deletion, resolution, pending-action handling, and scheduled reminders.

**[View Volume 1 — Functional Testing & Workflow Validation (PDF)](./pdf_documentation/testing_documentation.pdf)**

### Volume 2 — Telegram AI Agent Implementation

Documents the Telegram Parent Agent, connected workflow tools, tool descriptions, field recovery, conversational error management, and Telegram interaction scenarios.

**[View Volume 2 — Telegram AI Agent Implementation (PDF)](./pdf_documentation/telegram_agent_implementation.pdf)**

---

## Project Overview

The Workplace Error Management Automation System was developed to provide a structured way for working professionals to manage errors encountered during their daily operations.

Users interact with the system through Telegram using natural language. The AI Agent interprets requests and coordinates dedicated workflows to perform operations such as:

- Creating new error records.
- Detecting duplicate and recurring errors.
- Listing and searching existing records.
- Updating error information.
- Deleting selected records.
- Generating potential solutions.
- Marking errors as fixed.
- Managing pending actions and follow-ups.

The system is built around a modular architecture in which individual operations are developed and tested independently before being connected to the central Telegram AI Agent.

The implementation is organised into two major layers:

1. **Functional Testing & Workflow Validation** — A dedicated testing environment for validating the individual error-management workflows, data operations, matching behaviour, and pending-action scenarios.
2. **Telegram AI Agent Integration** — A conversational AI interface that connects the tested workflows as tools and coordinates error-management operations through natural-language requests.

---

## Key Capabilities

### Error Management

- **Error Creation:** Creates structured records from reported workplace errors.
- **Duplicate Detection:** Identifies matching error records and handles duplicate or recurring error reports.
- **Recurring Error Tracking:** Tracks repeated occurrences and maintains recurrence information.
- **Advanced Error Retrieval:** Searches and retrieves records using relevant text, date ranges, priorities, and other available filters.
- **Error Updating:** Modifies existing error information while identifying the intended record.
- **Error Deletion:** Handles deletion requests, including scenarios where multiple records match.
- **Error Resolution:** Supports solution generation, fix confirmation, and status updates.
- **Error History:** Maintains relevant occurrence, creation, and update information.

### AI-Assisted Error Investigation

- **Natural-Language Interaction:** Allows users to describe errors and request operations conversationally through Telegram.
- **AI-Assisted Solution Generation:** Generates troubleshooting guidance for reported errors.
- **Contextual Retrieval:** Uses available error details and previous records to support relevant responses.
- **Intent-Based Routing:** Directs requests to the appropriate workflow operation.
- **Clarification Handling:** Requests additional information when a user's request is incomplete or ambiguous.

### Pending-Action Management

- Creates pending actions when an operation requires user input or confirmation.
- Maintains the original request and relevant action context.
- Handles multiple matching records through user selection.
- Supports pending-action retrieval and resolution.
- Continues the original operation after the required information is received.

### Follow-Up & System Logging

- Maintains structured error records.
- Records system-level activity and operation logs.
- Tracks outstanding actions.
- Supports scheduled reminders for unresolved errors and follow-up activities.

---

## System Architecture

The project follows a modular architecture with independently developed workflow components connected to a central Telegram AI Agent.

### 1. Functional Testing & Workflow Validation

A dedicated testing environment was developed to validate the underlying operations before integrating them into the AI Agent.

The testing layer covers the major error-management functions and different execution scenarios.

| Workflow Component | Responsibility |
|---|---|
| Error Creation | Creates structured error records |
| Duplicate Detection | Identifies matching and recurring errors |
| Error Listing & Search | Retrieves records using filters and search criteria |
| Error Fixing | Handles resolution and fixed-status operations |
| Error Updating | Modifies existing error details |
| Error Deletion | Processes deletion and record-matching scenarios |
| Pending-Action Listing | Retrieves outstanding user decisions |
| Pending-Action Resolution | Processes user selections and continues operations |
| AI Solution Generation | Generates potential troubleshooting solutions |
| Scheduled Reminders | Supports follow-up for unresolved errors |

The testing environment was used to validate individual workflow behaviour, including successful operations, duplicate scenarios, missing information, multiple matches, and invalid state transitions.

### 2. Telegram AI Agent Integration

The Telegram AI Agent provides the central conversational interface.

The individual error-management workflows are connected to the Agent as tools, allowing it to select and execute the appropriate operation based on the user's request.

The integration also uses dedicated tool descriptions and field descriptions to support the recovery and interpretation of required workflow inputs.

This separates conversational reasoning from the underlying record-management operations.

The Parent Agent coordinates requests such as:

- Reporting a new error.
- Searching for previously recorded errors.
- Reviewing error details.
- Updating an existing record.
- Deleting a selected record.
- Requesting troubleshooting guidance.
- Confirming whether an error has been fixed.
- Resolving pending actions.

### 3. Advanced Record Matching & Retrieval

The system supports structured retrieval rather than relying only on a basic text search.

The tested retrieval workflow uses available search filters, date-from and date-to conditions, input filters, text matching, priority, and date/time ordering to identify relevant records.

When multiple records match an operation, the system can request a user selection through its pending-action mechanism instead of performing an uncertain update or deletion.

### 4. Pending-Action & Resolution Architecture

Pending actions support operations that cannot be completed immediately.

For example, when several error records match a user's update request, the system can preserve the request and ask the user to identify the intended record.

The follow-up response is then processed through the pending-action workflow, allowing the original operation to continue with the required context.

The same mechanism supports fix confirmation and other user-dependent decisions.

### 5. Data Management & System Logs

The system uses structured Google Sheets data storage to maintain operational records.

| Data Structure | Responsibility |
|---|---|
| Error Data | Stores reported errors and their associated details |
| Pending Actions | Maintains unresolved decisions and follow-up actions |
| System Logs | Records relevant system operations and activity |

The separation of these data structures supports organised record management, pending-action processing, and operational traceability.

---

## Error Management Lifecycle

The overall system supports the following lifecycle:

| Stage | System Behaviour |
|---|---|
| Report | User submits a workplace error |
| Capture | Error information is structured and recorded |
| Identify | Existing records are checked for duplicates or recurring errors |
| Retrieve | Users search and review recorded errors |
| Investigate | AI-assisted troubleshooting generates potential solutions |
| Manage | Error details can be updated or selected for deletion |
| Resolve | Fix information and resolution status are managed |
| Follow Up | Pending actions and scheduled reminders support unresolved issues |
| Record | Relevant operations are maintained in structured system logs |

---

## Technical Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| AI Agent | Natural-language processing and operation coordination |
| Telegram Bot API | Conversational user interface |
| Google Sheets | Structured error records, pending actions, and system logs |
| Code Nodes | Data validation, transformation, matching, and workflow logic |
| Workflow Tools | Modular execution of error-management operations |
| AI Model Integration | Error analysis and solution generation |
| Schedule Trigger | Scheduled follow-up and reminder execution |

---

## Demonstration Videos & Implementation Access

Nine detailed demonstration videos have been recorded for this project.

These recordings cover the system architecture, workflow explanations, implementation details, individual operations, execution behaviour, and practical testing scenarios.

The demonstrations were recorded to explain and verify how the complete system works, including its different workflows and Telegram-based interactions.

### Why the Demonstration Videos Are Not Publicly Uploaded

The recordings contain implementation-specific and environment-related information, including Telegram chat identifiers and other operational details.

To avoid exposing sensitive identifiers, connected-account information, and internal configuration, the nine demonstration recordings are being retained privately rather than uploaded to a public video platform.

The recordings are available for a controlled technical walkthrough when required for project evaluation or an authorised technical review.

### Complete n8n Workflow JSON Exports

The complete n8n workflow JSON exports have also been retained separately and are available for technical review.

They are not uploaded to this public repository or hosted in a separate private GitHub repository for this project. This is a deliberate decision to keep the complete implementation and environment-specific configuration under controlled access.

The workflow exports can be made available for an authorised technical review after any sensitive credentials, identifiers, and environment-specific values have been removed or safely substituted.

This public repository therefore focuses on the project architecture, technical documentation, workflow evidence, and demonstrated capabilities without exposing the underlying implementation assets.

---

## Engineering Focus

This project demonstrates practical experience in designing and coordinating a multi-workflow automation system involving:

- Modular workflow architecture.
- AI Agent and tool integration.
- Natural-language request processing.
- Structured record creation and management.
- Duplicate detection and recurring-record handling.
- Advanced filtering and search logic.
- Multi-match identification and selection.
- Context preservation across multi-step operations.
- Pending-action and clarification workflows.
- Conditional routing and validation.
- AI-assisted troubleshooting.
- Error resolution and follow-up automation.
- Scheduled workflow execution.
- Telegram-based conversational interaction.

The architecture separates individual business operations into dedicated workflow components, making the system easier to test, maintain, extend, and troubleshoot.

---

## Project Outcome

The Workplace Error Management Automation System brings error reporting, structured record management, troubleshooting assistance, resolution tracking, and follow-up operations into a unified conversational environment.

By combining independently tested workflow components with a Telegram-connected AI Agent, the project demonstrates how multiple automation components can work together as a coordinated system.

The result is a workplace error-management solution that goes beyond basic logging and supports the broader lifecycle of identifying, investigating, managing, and resolving operational errors.
