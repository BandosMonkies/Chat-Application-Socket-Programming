# Real-Time Chat Application — User Stories

**Status:** Phase 2 product backlog
**Source:** Submitted SRS, Test Plan, Test Case Update, and the implemented
application on `main`.

These stories describe user goals and observable acceptance criteria. They
complement—not replace—the GitHub implementation backlog. Issue references
identify related work; the current behavior and test evidence are recorded in
the [Sprint 2 test execution and traceability report](./sprint-2-test-execution.md).

## Functional user stories

### US-01 — Create an account and access the chat

**As a** new or returning user, **I want** to register, log in, and log out,
**so that** I can use the chat under my own protected account.

**Acceptance criteria**

- A user can register with a valid, unused username and password.
- Invalid registration data and invalid login credentials are rejected with a
  clear error; incorrect login attempts do not grant chat access.
- A successful login grants an authenticated session and access to chat.
- A user can log out, after which the session can no longer access protected
  chat functions.
- Passwords are stored as salted hashes, not plaintext.

**Traceability:** SRS authentication/security requirements; Issues #3 and #11.

### US-02 — Find a user and open a private conversation

**As an** authenticated user, **I want** to search the user list and select a
person, **so that** I can open the one-to-one conversation with them.

**Acceptance criteria**

- The chat view shows the available users and allows the list to be filtered
  by a search term.
- Selecting a user displays that conversation and identifies the selected
  person.
- A conversation request for an unknown user is rejected without exposing
  another user's private data.

**Traceability:** SRS user-list and messaging requirements; Issues #4, #10, and
#16.

### US-03 — Send and receive a direct message

**As a** chat participant, **I want** to send a text message to the selected
person and receive messages addressed to me, **so that** our conversation is
private to its participants.

**Acceptance criteria**

- A message can be sent only when a valid conversation is selected and the
  authenticated connection is available.
- A valid message is delivered to the sender and intended recipient, not to
  unrelated users.
- The application displays incoming and outgoing messages in the selected
  conversation.

**Traceability:** SRS messaging and recipient-routing requirements; Issues #5
and #16.

### US-04 — Keep and review conversation history

**As a** chat participant, **I want** messages to be saved and shown when I
reopen a conversation, **so that** I can review what was discussed earlier.

**Acceptance criteria**

- Valid direct messages are persisted in the application's SQLite database.
- Reopening a conversation retrieves its saved messages in chronological
  order.
- Message history is available only to an authenticated participant in that
  conversation.
- Persisted messages remain available after the server restarts.

**Traceability:** SRS message/history requirements and the phase-2 persistence
implementation; Issue #16 and the persistence cases in the Sprint 2 report.

### US-05 — Understand message sender and time

**As a** chat participant, **I want** each message to identify its sender and
time, **so that** I can understand who said what and when.

**Acceptance criteria**

- Each displayed message shows its sender and timestamp.
- Messages are displayed in chronological order.
- Messages from the current user are visually distinguishable from messages
  received from the other participant.

**Traceability:** SRS message metadata/order requirements; Issues #5 and #6.

### US-06 — See who is online

**As an** authenticated user, **I want** to see current presence and join/leave
activity, **so that** I know which users are connected.

**Acceptance criteria**

- The application shows the current online-user list.
- A join or disconnect updates the list and notifies other connected users.
- A user who disconnects is removed without ending unrelated users'
  connections.

**Traceability:** SRS presence and connection-management requirements; Issue
#10.

### US-07 — Get clear feedback when the connection drops

**As a** chat participant, **I want** to be told when the connection is lost
and see whether the app is reconnecting, **so that** I know when sending may be
unavailable.

**Acceptance criteria**

- The connection state is visible in the chat interface.
- On an unexpected connection close, the interface reports the loss and
  attempts to reconnect.
- Sending is disabled while the socket is unavailable and enabled again after
  reconnection.
- Reconnection and missed-message replay behavior must be verified separately
  before claiming complete recovery; see the Sprint 2 report's FR-20 result.

**Traceability:** SRS connection-failure notification requirement; Issue #13.

### US-08 — Receive safe feedback for invalid input

**As a** user, **I want** invalid account or message input to be rejected
without disrupting the application, **so that** mistakes do not become valid
messages or break my session.

**Acceptance criteria**

- Empty, malformed, oversized, or invalid account/message data is rejected with
  an appropriate response.
- Rejected content is not delivered as a chat message.
- The server remains usable after a rejected request.
- Authentication and protected chat actions require a valid session.

**Traceability:** SRS input-validation and security requirements; Issue #11 and
the Sprint 1/Sprint 2 negative tests.

## Quality requirements and verification

These are measurable system qualities rather than standalone user-interface
stories. Results below reflect the submitted Sprint 2 execution report; a local
test result is not a guarantee of production capacity.

| Requirement | Acceptance / verification target | Recorded status |
|---|---|---|
| Performance and response time | Measure delivery under the stated test workload; the SRS target is one second under normal expected load. | Sprint 2 report recorded 20 messages in 283.09 ms locally; not a production benchmark. |
| Concurrency and reliability | Multiple connected users exchange messages without loss or unrelated disconnection. | Concurrent test passed for its documented workload; sustained-load behavior is not established. |
| Input validation and security | Invalid input is rejected; unauthenticated access to protected functions is denied. | Covered by the test and security cases in the Sprint 2 report. |
| Scalability | Support multiple server instances with shared account, session, and message storage. | Not implemented: sessions remain process-local; the README documents the single-process limitation. |
| Dependency security | Runtime dependencies have no unresolved critical/high advisories. | Sprint 2 report records unresolved `npm audit` findings; remediation/sign-off is still required. |

## Related project records

- [GitHub Issues](https://github.com/BandosMonkies/Chat-Application-Socket-Programming/issues)
  contain the implementation, testing, integration, and delivery tasks. Issues
  are task records, not a substitute for these user-goal stories.
- [Sprint 2 test execution and traceability](./sprint-2-test-execution.md)
  records actual test outcomes and unverified requirements.
- [Phase 2 implementation addendum](./phase-2-implementation-addendum.md)
  records design decisions, limitations, and setup details.
