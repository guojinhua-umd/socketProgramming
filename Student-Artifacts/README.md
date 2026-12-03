# Student Artifacts — Socket Programming Project (Phase 3)

Example deliverables from the socket programming project (Fall 2026). In Phase 3, teams extended their Phase 2 single-client application into a server that handles multiple clients at once with shared state.

Student names have been removed (see "Anonymization" below).

| # | File | Deliverable | Project |
|---|---|---|---|
| 01 | `01_Architecture_Diagram_TermTrivia.png` | Architecture diagram | TermTrivia, multiplayer terminal trivia |
| 01 | `01_Sequence_Diagram_TermTrivia.png` | Sequence diagram | TermTrivia |
| 02 | `02_Requirements_TermTrivia.md` | Functional and non-functional requirements | TermTrivia |
| 03 | `03_Protocol_Specification_TermTrivia.md` | Application-layer protocol specification | TermTrivia |
| 04 | `04_Test_Plan_TermTrivia.md` | Test plan with results | TermTrivia |
| 05 | `05_Curiosity_Report_TaskLink.docx` | Curiosity Report (revised in Phase 3) | TaskLink, household chore chart |
| 06 | `06_Curiosity_Report_Phase1_TermTrivia.txt` | Curiosity Report (original Phase 1 version) | TermTrivia |
| 06 | `06_Ripple_Report_QuizClash.pdf` | Ripple Report, with AI-use and individual reflections | Quiz Clash, multi-room live quiz |
| 07 | `07_Test_Report_PartyOn.md` | Phase 3 multi-client test report | PartyOn, small-event planning |

## What each example shows

- **Architecture and sequence diagrams (TermTrivia).** The architecture diagram shows the client's reader thread, the server's thread per client, a lock per game, and the lock order. The sequence diagram walks through six labeled scenarios: two players answering at the same moment, a stalled client in another game, a disconnect and reconnect, and game end. It uses different arrow styles for requests, replies and server pushes.
- **Requirements (TermTrivia).** Each requirement (FR-01, NFR-01, …) names the protocol section that defines it, the phase it can be shown in, and the test IDs that check it.
- **Protocol specification (TermTrivia).** Covers message format, response codes, each command with example exchanges, server pushes, and how messages are framed and buffered.
- **Test plan (TermTrivia).** Grouped into normal operation, invalid input, network failure, message framing and concurrency tests. Each test is linked to a requirement and records the expected result, the actual result and pass/fail.
- **Curiosity Reports.** The TaskLink report revisits each Phase 1 question in a table: the original assumption, what the team learned, and whether it is resolved, with references to tests. The TermTrivia file is the original Phase 1 report, with problem exploration, curiosity questions and two short user interviews. Shown together, the two files show how the report changes between phases.
- **Ripple Report (Quiz Clash).** Covers effects on users, effects on teammates, the effects of networking decisions, and scale. It also has a section on AI use: what the tools helped with, and the team's view that relying on them reduced hands-on learning of socket programming and made it harder to divide the work.
- **Test report (PartyOn).** Lists the test setup, then covers simultaneous conflicting operations, notification order, failure isolation, slow-client protection, data surviving crashes and restarts, and load tests at 10–200 clients.

## Anonymization

- Course names and section numbers were removed.
- Team member names were replaced with "Student A", "Student B", and so on, in document headers, the Ripple Report's AI-tools list and its individual reflection headings, and a Word document's author metadata.
- In the TermTrivia protocol, test plan and sequence diagram, example player names in protocol messages (for example `CREATE_GAME <name> 3`) were changed to the placeholders Alice and Bob.
- In the Ripple Report PDF, pages 1–6 are unchanged. Pages 7–11 were rebuilt as images with a searchable text layer, so the original names are gone from the file and not just hidden.
- Apart from these changes, the content is the students' own work.
- Some files refer to other documents in the original submissions (for example `docs/phase3-test-report.md`). Those documents are not included here.
