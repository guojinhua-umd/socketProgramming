# Grading Rubric

## How to Use This Rubric

The project is worth **100%**, divided across three phases. Each phase lists its criteria and weights, followed by a description of excellent work and detailed performance levels for every criterion.

Each criterion is scored at one of three performance levels:

| Level | Credit Earned | General Description |
|---|---:|---|
| **High** | 90–100% of the criterion weight | Complete, correct, and specific. Meets every expectation for the criterion with clear evidence and few or no minor issues. |
| **Medium** | 70–89% of the criterion weight | Mostly complete and mostly correct. Core expectations are met, but some elements are vague, missing, inconsistent, or only partially working. |
| **Low** | 0–69% of the criterion weight | Incomplete, incorrect, or unsupported. Major expectations are missing or do not work. Missing work earns 0%. |

Example: a High score on a 5% criterion earns 4.5–5 points; a Medium score earns 3.5–4.4 points; a Low score earns 0–3.4 points.

---

## Phase 1: Curiosity Report and Detailed Design — 30%

| Criterion | Weight |
|---|---:|
| 1.1 Problem exploration and user evidence | 5% |
| 1.2 Target users, user stories, and value proposition | 5% |
| 1.3 Functional and nonfunctional requirements | 5% |
| 1.4 Architecture and sequence diagrams | 5% |
| 1.5 Protocol specification and message framing | 5% |
| 1.6 Data design, risks, and initial test plan | 5% |
| **Phase 1 Total** | **30%** |

### Excellent Phase 1 Work

Excellent Phase 1 work:

- Identifies a user need that is clearly supported by evidence
- Shows a strong connection between features and user value
- States specific, testable requirements
- Specifies a protocol detailed enough for another team to implement
- Explicitly addresses TCP message framing
- Presents a realistic plan for concurrency and shared state
- Identifies thoughtful risks, assumptions, and scalability questions

### 1.1 Problem Exploration and User Evidence — 5%

| Level | Criteria |
|---|---|
| **High** | Clearly defines the problem and why it matters. Includes meaningful curiosity questions that go beyond the obvious. Gathers evidence from real or realistic users and stakeholders (e.g., interviews, surveys, observations, existing tools) and explains how that evidence shaped the project direction. |
| **Medium** | Defines the problem, but the explanation of why it matters is general. Curiosity questions are present but mostly surface-level. User evidence is limited, mostly assumed, or not clearly connected to design decisions. |
| **Low** | Problem is vague or missing. Few or no curiosity questions. No user or stakeholder evidence, or the evidence is unrelated to the proposed application. |

### 1.2 Target Users, User Stories, and Value Proposition — 5%

| Level | Criteria |
|---|---|
| **High** | Identifies specific target users and stakeholders and describes their goals and pain points. User stories are complete (who, what, why) and cover the main features. The value proposition clearly explains what makes the application useful and how each major feature delivers that value. |
| **Medium** | Target users are identified but described broadly. User stories exist but are incomplete, generic, or miss key features. The value proposition is stated but only loosely connected to the features. |
| **Low** | Target users are missing or too general (e.g., "everyone"). User stories are missing or do not describe user goals. No clear value proposition, or features do not relate to user needs. |

### 1.3 Functional and Nonfunctional Requirements — 5%

| Level | Criteria |
|---|---|
| **High** | Functional requirements are specific, numbered, testable, and cover client, server, and protocol behavior, including error handling. Nonfunctional requirements address reliability, performance, usability, security, and scalability with measurable targets where appropriate (e.g., "supports at least 3 simultaneous clients"). |
| **Medium** | Most functional requirements are present, but some are vague or not testable. Nonfunctional requirements are listed but are general or lack measurable targets. Some error-handling or protocol requirements are missing. |
| **Low** | Requirements are missing, unorganized, or not testable. Functional and nonfunctional requirements are confused or absent. Major parts of the system are not covered. |

### 1.4 Architecture and Sequence Diagrams — 5%

| Level | Criteria |
|---|---|
| **High** | The architecture diagram clearly shows the client, server, TCP connections, request/response directions, shared data, logging, planned Phase 3 thread/task/event-loop structure, and any persistent storage. The sequence diagram traces at least one important interaction from connection through response, including message names. Diagrams are consistent with the requirements and protocol. |
| **Medium** | Diagrams are present and mostly accurate but omit some components (e.g., logging, shared data, or concurrency structure) or are inconsistent with the protocol. The sequence diagram is incomplete or lacks message details. |
| **Low** | Diagrams are missing, unreadable, or do not reflect a client-server design. No sequence diagram, or it does not represent a real interaction. |

### 1.5 Protocol Specification and Message Framing — 5%

| Level | Criteria |
|---|---|
| **High** | Every message type specifies its name, sender, receiver, required and optional fields, data types, valid values, and example request, success response, and error response. Explicitly defines a reliable framing strategy (delimiter, length prefix, or fixed header) and explains how partial reads and multiple messages in one read are handled. Covers character encoding, maximum message size, connection and disconnection sequence, session state, invalid-message handling, versioning, and server-initiated notifications. Another team could implement it. |
| **Medium** | Most message types are documented, but some fields, examples, or error responses are missing. A framing strategy is named but not fully explained (e.g., partial or combined reads are not addressed). Several supporting topics (encoding, size limits, versioning, disconnection) are missing or unclear. |
| **Low** | The protocol is incomplete or informal. No explicit framing strategy, or the design assumes one `send` equals one `receive`. Another team could not implement it from the document. |

### 1.6 Data Design, Risks, and Initial Test Plan — 5%

| Level | Criteria |
|---|---|
| **High** | Data structures list name, purpose, fields and types, ownership (client, server, or shared), validation rules, and mutability, with a plan for concurrent access in Phase 3; includes a schema if persistence is used. Risks, assumptions, and open questions are specific and include mitigation ideas. The test plan meets the minimums (3 normal, 3 invalid-input, 2 networking-failure, 2 framing, 2 planned concurrency tests), and each test includes ID, requirement tested, initial conditions, input, and expected result. |
| **Medium** | Data structures are described but miss some details (ownership, validation, or mutability). Risks are listed but are generic or lack mitigations. The test plan is present but is missing some required categories or test fields. |
| **Low** | Data design is missing or minimal. Risks and assumptions are absent. The test plan is missing or does not connect tests to requirements. |

---

## Phase 2: One Client and One Server — 30%

| Criterion | Weight |
|---|---:|
| 2.1 Correct TCP connection and communication | 6% |
| 2.2 Protocol and message-framing implementation | 6% |
| 2.3 Meaningful application functionality | 6% |
| 2.4 Input validation and error handling | 5% |
| 2.5 Logging, graceful termination, and resource cleanup | 3% |
| 2.6 Code quality, testing, documentation, and demonstration | 4% |
| **Phase 2 Total** | **30%** |

### Excellent Phase 2 Work

Excellent Phase 2 work:

- Operates reliably without arbitrary timing assumptions
- Correctly reconstructs protocol messages
- Provides useful functionality
- Handles invalid requests without crashing
- Separates networking, protocol, and application logic
- Includes clear setup instructions and repeatable tests

### 2.1 Correct TCP Connection and Communication — 6%

| Level | Criteria |
|---|---|
| **High** | The server creates, binds, and listens on a configurable port. The client connects using a configurable hostname/IP and port. Requests and responses are exchanged reliably across repeated runs. Connection errors (server unavailable, invalid host or port) are detected and reported clearly. No hard-coded machine-specific addresses. |
| **Medium** | Client and server connect and communicate in normal cases, but the host or port is hard-coded, communication is occasionally unreliable, or some connection errors are not reported clearly. |
| **Low** | The client and server cannot connect or communicate reliably, or the program crashes on common connection problems. |

### 2.2 Protocol and Message-Framing Implementation — 6%

| Level | Criteria |
|---|---|
| **High** | The implementation matches the documented protocol. Messages are framed correctly, partial reads are buffered and reassembled, and multiple messages arriving in one read are processed separately. Success and error responses are structured. No reliance on `sleep` or arbitrary delays to separate messages. Any changes from the Phase 1 design are documented and justified. |
| **Medium** | The protocol mostly matches the specification and works in normal cases, but partial or combined reads are not fully handled, or there are undocumented differences from the specification. |
| **Low** | No real framing (assumes one `send` equals one `receive`), relies on timing delays, or the implementation does not follow the documented protocol. |

### 2.3 Meaningful Application Functionality — 6%

| Level | Criteria |
|---|---|
| **High** | At least three useful operations work correctly, including at least one server-side data update. The features deliver the value proposition from Phase 1, and the client interface is clear and easy to use. |
| **Medium** | Three operations exist but some are trivial, partially working, or only weakly connected to the value proposition. The interface is usable but confusing in places. |
| **Low** | Fewer than three operations work, there is no server-side data update, or the functionality does not provide meaningful user value. |

### 2.4 Input Validation and Error Handling — 5%

| Level | Criteria |
|---|---|
| **High** | Validates user input on the client and all incoming messages on the server. Demonstrates recovery from at least four required error scenarios (e.g., server not running, invalid port, empty command, unknown command, missing field, invalid value, unexpected disconnect). Error messages are useful and do not reveal sensitive details. No unhandled exceptions or abrupt termination. |
| **Medium** | Handles some invalid inputs and fewer than four error scenarios reliably. Error messages are present but vague, or some edge cases cause unexpected behavior without crashing. |
| **Low** | Little or no validation. Invalid input or unexpected disconnects crash the client or server or produce unhandled exceptions. |

### 2.5 Logging, Graceful Termination, and Resource Cleanup — 3%

| Level | Criteria |
|---|---|
| **High** | The server log has timestamps and records startup, listening address and port, client connection and identifier, request type and outcome, validation or protocol errors, client disconnection, and shutdown. Sensitive data is not logged. The client and server terminate gracefully, and sockets and other resources are closed properly. |
| **Medium** | Logging covers most required events but lacks timestamps or misses some events. Termination works but resources are not always released cleanly (e.g., socket left open on error). |
| **Low** | Logging is missing or minimal. Programs must be force-killed, or resources are not released. |

### 2.6 Code Quality, Testing, Documentation, and Demonstration — 4%

| Level | Criteria |
|---|---|
| **High** | Code separates networking, framing, protocol validation, application logic, data management, user interface, and logging. Names are meaningful, functions are focused, formatting is consistent, and comments are useful. The README gives clear build and run instructions. The Phase 2 test report has actual results and pass/fail status, and tests are repeatable. The demonstration covers all required items, and each team member explains at least one technical component. |
| **Medium** | Code is readable but responsibilities are partly mixed (e.g., large functions combining networking and logic). Instructions or the test report are incomplete. The demonstration misses some required items or not all members participate. |
| **Low** | Code is disorganized or in one large function. Missing README or instructions. Few or no tests documented. Demonstration is missing or does not show required functionality. |

---

## Phase 3: Multiple Clients and One Server — 40%

| Criterion | Weight |
|---|---:|
| 3.1 Multiple simultaneous client support | 7% |
| 3.2 Shared-state correctness and synchronization | 7% |
| 3.3 Reliability and failure isolation | 5% |
| 3.4 Final functionality and user value | 5% |
| 3.5 Concurrent, failure, and load testing | 5% |
| 3.6 Final demonstration | 4% |
| 3.7 Scalability analysis | 3% |
| 3.8 Final documentation and Ripple Report | 4% |
| **Phase 3 Total** | **40%** |

### Excellent Phase 3 Work

Excellent Phase 3 work:

- Supports simultaneous clients predictably
- Protects shared data from races and corruption
- Keeps serving active clients when another fails
- Demonstrates deliberate conflict-resolution behavior
- Provides evidence from concurrency and stress tests
- Clearly identifies scalability limits
- Connects technical decisions to user and stakeholder value

### 3.1 Multiple Simultaneous Client Support — 7%

| Level | Criteria |
|---|---|
| **High** | The server supports at least three simultaneously connected clients using an approved concurrency approach (thread per client, thread pool, async I/O, event loop, or selector). One client does not block others. Each connection has a unique identifier or session. The design document explains why the approach was chosen and how sessions are represented and cleaned up. |
| **Medium** | Multiple clients can connect, but one slow or idle client sometimes delays others, session identification is incomplete, or the concurrency design is not fully explained. |
| **Low** | The server handles only one client at a time, or multiple clients cause crashes, hangs, or mixed-up responses. |

### 3.2 Shared-State Correctness and Synchronization — 7%

| Level | Criteria |
|---|---|
| **High** | At least one resource is shared across clients. Access to shared mutable data is synchronized where needed (or the design otherwise guarantees safe access, such as a single-threaded event loop), with no observed races or corrupted data. Conflict behavior (e.g., two users reserving the same slot or editing the same record) is deliberately designed, documented, and tested. The design explains which operations need synchronization, how it is implemented, and how deadlocks or excessive lock contention are avoided. If server push is used, notifications are distinguished from responses and do not corrupt client input. |
| **Medium** | Shared state exists and usually works, but synchronization is incomplete (some shared operations are unprotected), conflict behavior is only partly defined or tested, or the documentation does not explain locking decisions. |
| **Low** | No shared state, no synchronization of shared mutable data in a concurrent design, or shared data becomes inconsistent or corrupted under concurrent use. Conflict behavior is undefined. |

### 3.3 Reliability and Failure Isolation — 5%

| Level | Criteria |
|---|---|
| **High** | Errors from one client (malformed data, invalid request, unexpected disconnect) are isolated to that session, and other clients continue normally. Resources are cleaned up when a client leaves. The server handles invalid state transitions, requests for missing data, graceful shutdown, and restart correctly. |
| **Medium** | Most client failures are isolated, but some cause delays, leaked resources, or affect other clients. Shutdown or restart behavior is not fully reliable. |
| **Low** | A single client failure crashes the server or disrupts other clients. Resources are not cleaned up. |

### 3.4 Final Functionality and User Value — 5%

| Level | Criteria |
|---|---|
| **High** | The final application is complete and polished. The distinctive value-creating feature works and clearly benefits multiple concurrent users. Features reflect the revised Curiosity Report and user feedback, and technical decisions are clearly tied to user and stakeholder value. |
| **Medium** | Core features work, but the distinctive feature is limited or incomplete, or the connection between features and user value is weak. |
| **Low** | The application is incomplete, key features do not work, or there is no clear value for users. |

### 3.5 Concurrent, Failure, and Load Testing — 5%

| Level | Criteria |
|---|---|
| **High** | The final test report includes the Phase 1 and Phase 2 tests plus all ten required concurrent-operation tests and all required reliability tests, with actual results and pass/fail status. A scripted load or stress test records the number of clients, number of requests, duration, successful and failed requests, approximate response time, and observed limitations. Failures are explained honestly. |
| **Medium** | Many required tests are present, but some concurrency or reliability tests are missing, results are incomplete, or the load test is informal or missing key measurements. |
| **Low** | Few or no concurrency, reliability, or load tests. Results are missing or not credible. |

### 3.6 Final Demonstration — 4%

| Level | Criteria |
|---|---|
| **High** | The demonstration shows all required items: server startup, at least three simultaneous clients with session information, shared state, concurrent operations, a conflicting operation and its resolution, an unexpected client disconnect with continued service for others, a malformed request, graceful termination, server logs, the distinctive feature, and a brief scalability discussion. It runs smoothly and all team members participate. |
| **Medium** | Most required items are shown, but a few are missing or do not work as expected, or participation is uneven. |
| **Low** | Many required items are missing, the system fails during the demonstration, or team members do not participate. |

### 3.7 Scalability Analysis — 3%

| Level | Criteria |
|---|---|
| **High** | Discusses expected behavior with 10 and 100 clients, and identifies specific bottlenecks (memory per client, thread or task growth, logging overhead, shared-data contention, bandwidth, storage, single-server failure). Uses load-test evidence where possible and proposes realistic improvements (e.g., thread pooling, async processing, caching, load balancing, replication) tied to the identified limits. |
| **Medium** | Discusses scalability in general terms. Some bottlenecks are identified but not explained, or proposed improvements are not connected to the current design. |
| **Low** | Scalability analysis is missing, superficial, or claims the system will scale without justification. |

### 3.8 Final Documentation and Ripple Report — 4%

| Level | Criteria |
|---|---|
| **High** | The final technical report contains all required sections (revised Curiosity Report, problem statement and value proposition, requirements, architecture and sequence diagrams, concurrency design, protocol, data structures, error handling, test results, known limitations, scalability analysis, and team contributions) and matches the submitted implementation. The Ripple Report thoughtfully addresses effects on users, teammates, networking decisions, scale, and AI tool use, and each member submits an individual reflection. |
| **Medium** | Most sections are present but some are outdated, inconsistent with the code, or shallow. The Ripple Report covers the required parts only briefly or misses one or two parts. |
| **Low** | Documentation is missing major sections or does not match the implementation. The Ripple Report or individual reflections are missing or superficial. |
