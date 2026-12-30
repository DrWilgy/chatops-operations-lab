# Acceptance criteria

These scenarios describe planned behavior. Use synthetic records and a controllable failure point for each external call. Start each test with an independent fixture.

| Scenario | Expected observation |
| --- | --- |
| Unauthorized space | Reject the request with access guidance. Create no ticket or job. Throttle repeated requests. |
| Invalid customer, unknown setting or redundant request | Explain the validation result before creating a ticket. |
| Tracker cannot create a ticket | Do not dispatch a job. Record the failure with a tracking ID. |
| Missing ticket, invalid status or mismatched customer, field or desired value | Runner refuses the change. No PATCH reaches the API. |
| Initial runner GET fails or tracker fails to acknowledge the snapshot | No PATCH. Log the runner error. The bot waits for the deadline. |
| Normal change | Save the before snapshot, PATCH only the requested field, GET again, record verification, close the ticket and notify the originating space through polling. |
| Another actor already applied the change | Record that the setting already matches. Skip PATCH. |
| Unrelated field changes | Preserve it and verify the requested field independently. |
| Duplicate delivery of the same job | Claim the operation once. A separate future ticket for the same customer remains possible. |
| PATCH times out | Read back state before considering any retry. Escalate uncertain outcomes without replaying the change. |
| Verification fails or returns a conflicting target value | Preserve runner logs. Without confirmation the bot alerts SRE at the deadline. Never roll back automatically. |
| Write succeeds but ticket update fails | Polling flags the overdue ticket. An operator can correlate the job log and current setting without rerunning the job. |
| Bot restarts mid-job | Resume monitoring from SQLite. Do not dispatch another job. |
| Runner exits after snapshot but before PATCH | No change. No immediate bot alert. At the deadline SRE receives an unconfirmed outcome. |
| Closed ticket without a completion comment | Report closure to the requester and stop monitoring. |
| Authorized manual closure before runner validation | No PATCH. Report ticket closure without claiming execution. Stop polling without a timeout alert. |
| Manual closure during execution | Stop polling. Do not infer that the job succeeded or was cancelled. |
| Success comment on an open ticket | Continue polling until Closed or timeout. |
| Ticket closes after SRE handoff | No further polling, duplicate alert or requester notification, even after a bot restart. |

## Review exercise

Compare two runs. In one, stop the runner just before PATCH. In the other, lose the final ticket update after a successful PATCH. Both should produce the same bot alert. Use the tracking ID to compare runner logs, ticket history and actual configuration. What does each source prove?
