# Architecture

The initial lab uses Python, FastAPI and SQLite. A local runner executes predefined jobs. A later Docker Compose profile will use Jenkins with the same ticket validation and verification rules.

## Browser views

| View | What to inspect |
| --- | --- |
| Chat | Simulated user and space, commands, acknowledgments and SRE alerts |
| Operations | Current synthetic customer settings and job activity |
| Work Tracker | Ticket history, sanitized snapshots, runner comments and status |
| Events | Logs filtered by a tracking ID shared across all components |

The browser simulates identity for testing. It is not a production authentication system.

## Changing one setting

```mermaid
sequenceDiagram
    participant Chat
    participant Bot
    participant Tracker
    participant Runner
    participant API
    Chat->>Bot: Enable voicemail for ACME-001
    Bot->>Bot: Check permissions, inputs and current state
    Bot->>Tracker: Create ticket for validated change
    Tracker-->>Bot: Ticket ID
    Bot->>Bot: Persist monitoring record
    Bot-->>Chat: Acknowledge ticket
    Bot-)Runner: Dispatch once with ticket ID and requested change
    par Runner execution (successful change)
        Runner->>Tracker: Validate ticket status and requested change
        Runner->>API: GET current configuration
        Runner->>Tracker: Record sanitized before snapshot
        Tracker-->>Runner: Confirm saved
        Runner->>API: PATCH requested field only
        Runner->>API: GET and verify requested field
        Runner->>Tracker: Record verification details
        Runner->>Tracker: Set status to Closed as final action
    and Independent bot monitoring
        loop Until ticket closed or handed to SRE
            Bot->>Tracker: Read ticket
            Tracker-->>Bot: Ticket status
            alt Ticket status is Closed
                Bot-->>Chat: Report ticket closure to requesting space
            else Deadline reached without confirmation
                Bot-->>Chat: Alert SRE that outcome is unknown
            end
        end
    end
```

Only the runner can modify customer settings. If the target already matches at execution time, it skips the PATCH, records the no-op and closes the ticket.

## Why the ticket comes first

The bot saves the ticket ID, tracking ID, originating space and deadline in SQLite before dispatch. It can then resume polling after a restart without submitting another job. It never stores a Jenkins build ID, polls Jenkins or receives a callback.

The runner independently validates the ticket and waits for the tracker to acknowledge the pre-change snapshot before writing. The runner sets the ticket to **Closed** as its last action. The bot uses that status alone to stop monitoring and report ticket closure. Comments help operators investigate but never control polling. If the runner exits before closing the ticket, the bot keeps polling until closure or timeout.

## Manual closure

An operator who closes a ticket manually is responsible for recording why they intervened, what they did and any remaining uncertainty in a ticket comment. The bot stops polling on closure even if the comment is missing.

Anyone with permission to close the ticket can end monitoring. The original workflow trusted practitioners to exercise that authority. The bot reports “Ticket closed” without claiming the requested setting changed. A runner that finds the ticket already closed at validation must skip execution. Closing a ticket after validation does not cancel an in-flight job.

A possible enhancement is to inspect the actor on the transition to Closed. This could distinguish runner closure from a manual override in the notification while preserving both as reasons to stop polling. The baseline requires no actor check.

## Handoff to SRE

A timeout means **completion unconfirmed**. The runner might still be working, might have exited before writing, or might have applied the change and lost the final ticket update. The bot alerts SRE with the ticket and tracking IDs. It neither retries the change nor closes the ticket.

After notifying the requester or successfully handing off to SRE, the bot removes the outstanding record. An open ticket can therefore have no active monitor. SRE uses the ticket ID to locate the runner logs and checks the current configuration before deciding what to do next.
