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

## Voice configuration card

An operator mentions the bot with `@bot voiceconfig`. Check the sender and space before showing a simulated Webex Adaptive Card. Reject unauthorized requests with access guidance. The card stays in the conversation.

| Field | Rule |
| --- | --- |
| Region | Required. Select the regional service explicitly. Never search other regions on failure. |
| Customer ID | Required within the selected region. |
| Org ID | Required. Verify the organization belongs to that customer. Display its resolved name. |
| Assignment ID | Optional. A supplied ID must identify a seat in that organization. |
| Setting and desired value | Required. Start with voicemail and explicit Enable or Disable choices. |

Use one local API with regional paths to simulate separate hosts. Seed US / ACME-001 / ORG-1001 and EU / ACME-001 / ORG-2001 to exercise ID collisions.

On Send, recheck the sender and space, validate the target and read current settings. A valid seat goes directly to ticket creation if a change is needed. A blank Assignment ID requests all seats. A malformed or unknown ID must never expand the scope.

For all seats, show a second card before creating a ticket. Example for a three-seat fixture:

> Enable voicemail for every seat in Acme Corporation (US / ACME-001 / ORG-1001)? This affects all 3 seats. Confirm or Cancel.

Bind confirmation to the original sender, space, target, setting and value. Accept it once. Revalidate before ticket creation. If the seat list changes, require a fresh confirmation. Cancel creates no ticket. Record scope explicitly on the ticket. A missing seat ID on a single-seat job is an error.

## Changing one setting

```mermaid
sequenceDiagram
    participant Chat
    participant Bot
    participant Tracker
    participant Runner
    participant API
    Chat->>Bot: @bot voiceconfig
    Bot->>Bot: Authorize sender and space
    Bot-->>Chat: Show inline card
    Chat->>Bot: Send target, setting and value
    Bot->>API: GET target and current settings
    Bot->>Bot: Validate identity, scope and requested change
    opt All seats
        Bot-->>Chat: Show organization and change summary
        Chat->>Bot: Confirm
        Bot->>Bot: Revalidate authorization and scope
    end
    Bot->>Tracker: Create ticket for validated change
    Tracker-->>Bot: Ticket ID
    Bot->>Bot: Persist monitoring record
    Bot-->>Chat: Acknowledge ticket
    Bot-)Runner: Dispatch once with ticket ID and requested change
    par Runner execution (successful change)
        Runner->>Tracker: Validate ticket status and requested change
        Runner->>API: GET current configuration
        Runner->>Runner: Match returned IDs and seat scope to ticket
        Runner->>Tracker: Record sanitized before snapshot
        Tracker-->>Runner: Confirm saved
        Runner->>API: PATCH requested field only
        API-->>Runner: 204 No Content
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

## Execution scope

Only the runner can request changes. It checks the GET result against the ticket before writing. The API also validates target relationships on write. If the entire target already matches, the runner records a no-op and closes the ticket.

For a confirmed organization change, the runner sends one PATCH with the requested setting to the organization's all-seats endpoint. The API handles propagation. For a single seat, the runner sends one PATCH to that assignment's settings endpoint. Both operations leave unrelated settings alone.

Both PATCH endpoints are synchronous. The API commits the change before returning `204 No Content` with an empty body. The runner skips JSON parsing and immediately issues a fresh GET against the same scope to verify the requested field.

If verification shows mixed results or cannot confirm full coverage, record available evidence, leave the ticket open and follow the normal timeout procedure. Never replay an uncertain request as a series of seat changes.

For a future API without an organization operation, a separate runner could enumerate assignments and update only those that differ. This is outside the initial lab.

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
