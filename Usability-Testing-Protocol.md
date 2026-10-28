# Usability Testing Protocol

## 1. Purpose

The purpose of this protocol is to plan usability tests for Brevetto, a document and contract management solution designed to support Coltebienes personnel and tenants in managing documents, validating document classifications, and handling contract-related processes.

The tests will evaluate whether users can complete representative tasks through the application interface in a clear, efficient, and understandable way. They will also help identify usability problems that may prevent users from completing their tasks successfully.

This protocol is prepared during Sprint 2. The usability sessions, data collection, and evaluation of results are planned for Sprint 3.

## 2. Scope

The usability evaluation will focus on the user-facing workflows available in the Sprint 2 MVP and relevant to the selected participants.

The planned evaluation will consider:

- Clarity of navigation and interface labels.
- Ease of locating and managing documents.
- Understanding of document classification and validation.
- Ease of completing contract-related tasks, including policy renewal where supported.
- Clarity of system feedback after user actions.
- Users' perceived ease of use and satisfaction.

The evaluation will only include functionality available in the version selected for testing. If a planned task depends on functionality that is not implemented or accessible, it will be recorded as a limitation rather than treated as a participant failure.

## 3. Objectives

The usability tests aim to:

1. Determine whether Coltebienes personnel and tenants can understand the interface without unnecessary assistance.
2. Evaluate whether users can complete representative document management tasks.
3. Identify navigation problems, confusing terminology, missing feedback, and avoidable errors.
4. Measure task completion time, success rate, number of errors, and user satisfaction.
5. Gather observations that can guide future interface improvements.

## 4. Participants

The planned participants belong to two user groups.

| User group | Description | Main evaluation focus |
|---|---|---|
| Coltebienes personnel | Employees involved in document management, document validation, or contract administration. | Document registration, classification, validation, and administrative workflows. |
| Tenants | Users who interact with the organization to manage or submit documents related to their contracts. | Finding the appropriate section, submitting documents, understanding feedback, and completing relevant contract-related tasks. |

### 4.1 Participant selection

Participants should represent the intended users of the system and, where possible, have different levels of experience with digital document management tools.

The final number of participants will be defined before the Sprint 3 sessions, according to availability and the project team's access to representative users.

Participation must be voluntary. Participants should receive a brief explanation of the purpose of the session and how their observations will be used.

### 4.2 Participant preparation

Before each session, the facilitator will:

- Explain that the test evaluates the product, not the participant.
- Describe the session procedure and approximate duration.
- Obtain the necessary consent to record observations or the session, if recording is planned.
- Avoid exposing real confidential documents, personal information, or sensitive contract data.
- Provide a test account and suitable sample data, where required.

## 5. Test environment and materials

The sessions will use the Brevetto interface available in the version selected for Sprint 3 testing.

The team will prepare:

- A computer and browser compatible with the application.
- A test environment and test accounts with the appropriate access permissions.
- Sample documents and contract information that do not expose confidential data.
- The task descriptions included in this protocol.
- A facilitator's observation sheet.
- A timer or equivalent method for recording task duration.
- A post-test satisfaction questionnaire.

The team will record the application version and relevant environment details before each session so that observations can be interpreted in context.

## 6. Test method

The planned method is task-based usability testing.

Each participant will be given a set of realistic scenarios and asked to complete the corresponding tasks using the application. The facilitator will observe the participant's behavior without immediately explaining how to perform the task.

If a participant becomes blocked, the facilitator may provide assistance according to a predefined rule. Any assistance provided must be recorded because it affects the interpretation of task success.

After completing the tasks, participants will answer questions about their experience and perceived difficulty.

The team will distinguish between:

- **Unaided success:** the participant completes the task without assistance.
- **Assisted success:** the participant completes the task after receiving help.
- **Failure:** the participant cannot complete the task or reaches an incorrect outcome.
- **Blocked task:** the task cannot be performed because the necessary functionality is unavailable or the test environment prevents it.

## 7. Planned usability tasks

The following tasks are proposed for the Sprint 3 evaluation. Before execution, the team must verify that each task is supported by the selected MVP version and adjust the wording to match the implemented interface.

| ID | User group | Scenario and task | Expected outcome |
|---|---|---|---|
| UT-01 | Coltebienes personnel | You have received a document related to a contract. Use Brevetto to locate the appropriate section and register the document using the information provided. | The document is registered successfully, and the interface communicates the result clearly. |
| UT-02 | Coltebienes personnel | A document has been registered and needs to be classified. Find the document and validate or select the appropriate classification using the information supplied. | The participant identifies the correct document and completes the supported classification or validation workflow. |
| UT-03 | Tenants | You need to submit a document associated with your contract. Locate the appropriate section and submit the provided sample document. | The document is submitted through the available workflow, and the participant can understand whether the action succeeded. |
| UT-04 | Tenants, if supported by the MVP | You have been asked to renew a policy associated with your contract. Locate the relevant contract or policy section and follow the available renewal workflow. | The participant locates the relevant information and completes the renewal steps supported by the tested version. |
| UT-05 | Coltebienes personnel or tenants, depending on permissions | After performing an action, determine whether the system has accepted it and identify what should happen next. | The participant correctly interprets the interface feedback and identifies the next appropriate step. |

**Task availability note:** UT-04 and any task involving confirmation, validation, or renewal must be checked against the implemented MVP before sessions are scheduled. If a workflow is unavailable, the team must document the limitation and must not claim that the participant failed to use a feature that does not exist.

## 8. Hypotheses and research questions

The hypotheses below are assumptions to be evaluated during Sprint 3. They are not results or confirmed findings.

| ID | Hypothesis | Research question | Related tasks |
|---|---|---|---|
| H-01 | Users can locate the appropriate document management section without significant difficulty. | Can participants find where to register or submit a document? | UT-01, UT-03 |
| H-02 | The labels and available options help users select an appropriate document classification. | Can Coltebienes personnel identify and complete the correct classification or validation action? | UT-02 |
| H-03 | The document submission workflow is understandable to tenants. | Can tenants submit a document and determine whether the operation succeeded? | UT-03 |
| H-04 | Contract-related information and actions are sufficiently clear for users to locate the relevant policy workflow, when available. | Can participants locate the relevant contract or policy information and understand the next steps? | UT-04 |
| H-05 | System feedback helps users understand the result of their actions and what to do next. | Do participants correctly interpret success messages, errors, and next-step instructions? | UT-01–UT-05, where applicable |

## 9. Evaluation criteria and metrics

The team will use measurable criteria to evaluate task performance. The thresholds below are proposed targets for the planned evaluation; they must be reviewed and approved before the sessions begin.

| Metric | Definition | Proposed target |
|---|---|---|
| Task success rate | Percentage of attempted, evaluable tasks completed successfully without assistance. | At least 80% overall. |
| Assisted completion rate | Percentage of attempted, evaluable tasks completed successfully with facilitator assistance. | Report the observed percentage and compare it with unaided completion. |
| Task completion time | Time from the participant beginning a task until successful completion or the predefined stopping point. | Establish a baseline from the Sprint 3 sessions and identify tasks with unusually long completion times. |
| Error count | Number of observable mistakes, incorrect selections, unsuccessful attempts, or recoverable missteps during a task. | Identify recurring errors and prioritize those that prevent task completion or create uncertainty. |
| Satisfaction | Participant's rating of the overall experience after the session. | Average rating of at least 4 out of 5, using the same questionnaire for all participants. |
| Assistance required | Number of times the facilitator must intervene to help a participant continue. | Record all interventions and investigate repeated assistance needs. |

### 9.1 Measurement rules

- Task success will be determined using the expected outcome defined for each task.
- Completion time will be recorded in seconds or minutes using the same method for all participants.
- Errors and assistance will be recorded consistently by the observer.
- Tasks blocked by missing functionality or environment failures will be reported separately and excluded from the denominator of evaluable task success rates.
- Satisfaction will be measured using the same rating scale for all participants.
- Results will be reported by task and, where the sample allows meaningful comparison, by participant group.

The team must document the final metric definitions and thresholds before executing the sessions. The proposed targets are evaluation criteria, not claims about current product performance.

## 10. Post-test questions

After completing the tasks, participants will be asked the following questions:

1. How easy or difficult was it to complete the tasks? Rate your experience from 1 (very difficult) to 5 (very easy).
2. Was any label, instruction, or option unclear? If so, which one?
3. At what point, if any, were you unsure what to do next?
4. Did the system provide enough feedback after your actions?
5. Which task was the most difficult, and why?
6. What would you change to make the application easier to use?
7. Is there anything you expected the system to do that it did not do?

The facilitator may ask follow-up questions to clarify an observation without leading the participant toward a preferred answer.

## 11. Session procedure

Each session will follow the same general procedure.

1. **Introduction:** Explain the objective, session structure, privacy considerations, and consent procedure.
2. **Context:** Confirm the participant's user group and relevant experience without collecting unnecessary personal information.
3. **Task execution:** Present the tasks one at a time and observe the participant's actions.
4. **Observation:** Record task outcome, completion time, errors, assistance, and notable comments.
5. **Post-test questionnaire:** Ask the participant to rate the experience and answer the open-ended questions.
6. **Closing:** Thank the participant and explain how the observations will inform product improvements.

The facilitator should avoid demonstrating the correct solution before a task, unless assistance is required under the session rules.

## 12. Data collection and analysis

For each session, the team will record:

- Session identifier, date, and participant group.
- Application version and test environment.
- Task identifier and expected outcome.
- Task completion status: unaided success, assisted success, failure, or blocked.
- Completion time.
- Observed errors and assistance provided.
- Relevant participant comments.
- Post-test satisfaction rating.
- Any usability issue identified.

The team will analyze the results by looking for recurring errors, tasks with low success rates, excessive completion times, repeated requests for assistance, and comments indicating confusion.

Each usability issue should be described with its observed behavior, affected task, impact on the user, and supporting evidence. Recommendations should be linked to the evidence collected rather than based only on assumptions.

## 13. Roles and responsibilities

| Role | Responsibility |
|---|---|
| Test facilitator | Explains the session, presents tasks, follows the protocol, and avoids influencing participant decisions. |
| Observer or note-taker | Records task outcomes, time, errors, assistance, and relevant comments. |
| Development team | Reviews usability findings and evaluates possible improvements. |
| Product Owner or project representative | Helps confirm that tasks reflect realistic user needs and that findings align with product priorities. |
| Participant | Attempts the tasks and provides honest feedback about the experience. |

One team member may perform more than one role when necessary, provided the session is conducted consistently and observations are recorded accurately.

## 14. Ethical and privacy considerations

- Participation should be voluntary.
- Participants must be informed about the purpose of the session and any planned recording.
- The team should use sample or anonymized information instead of real confidential documents or sensitive contract data.
- Personal information should be limited to what is necessary for the evaluation.
- Session notes and recordings, if any, should be stored with access restricted to the authorized project team.
- Findings should be reported without unnecessarily identifying individual participants.

## 15. Limitations and dependencies

The usability evaluation depends on the availability of a testable MVP, representative participants, suitable test accounts, and realistic sample data.

Some planned tasks may require functionality that is not available in the current version. Such tasks must be revised or recorded as blocked before interpreting the results.

The usability protocol does not replace automated tests or functional test cases. It complements them by examining how people understand and interact with the application.

## 16. Schedule

| Sprint | Planned activity | Status |
|---|---|---|
| Sprint 2 | Define user groups, tasks, hypotheses, research questions, metrics, and session procedure. | Protocol preparation |
| Sprint 3 | Recruit participants, conduct sessions, collect observations, and analyze results. | Planned |
| Sprint 3 or subsequent iteration | Prioritize usability issues and propose improvements based on findings. | Dependent on test results |

## 17. Deliverables and evidence

The planned evidence for the usability evaluation includes:

- Final version of this protocol.
- Confirmed task list and evaluation criteria.
- Session observation sheets.
- Completed metric records and post-test questionnaires.
- Summary of usability findings.
- Prioritized recommendations for improvement.

The session evidence and results will be added after the usability tests are conducted in Sprint 3.

## 18. Sprint 2 completion criteria

This deliverable will be considered prepared for Sprint 2 when:

- [ ] The target participant groups are defined.
- [ ] The tasks represent realistic user goals and match available functionality.
- [ ] The hypotheses and research questions are aligned with the tasks.
- [ ] Evaluation criteria are measurable and their definitions are documented.
- [ ] The session procedure and data collection method are defined.
- [ ] Privacy and consent considerations are addressed.
- [ ] The protocol is documented in the Wiki and ready for review before Sprint 3.

**Current status:** Planning document for Sprint 2. Usability sessions have not been reported as executed. Execution and results will be documented during Sprint 3.