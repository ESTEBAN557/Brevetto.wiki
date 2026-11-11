<html>
<body>
<!--StartFragment--><h1><span>Usability Testing Results – Sprint 3</span></h1><h2><span>1. Introduction</span></h2><p><span>This document presents a simulated usability evaluation of the Brevetto platform, based on the usability testing protocol prepared during Sprint 2.</span></p><p><span>The evaluation focuses on the main workflows available to administrative personnel and customers.</span></p><p><strong><span>Data classification:</span></strong><span> The participant profiles, task measurements, observations, satisfaction scores, and results below are fictional values created for an academic simulation. No real participant sessions were conducted and these values must not be interpreted as empirical evidence.</span></p><h2><span>2. Testing Objectives</span></h2><p><span>The main objectives are:</span></p><ul><li><p><span>Evaluate the ease of use of the Brevetto platform.</span></p></li><li><p><span>Identify difficulties when registering documents.</span></p></li><li><p><span>Evaluate the understanding of AI-assisted classification.</span></p></li><li><p><span>Analyze the customer document submission process.</span></p></li><li><p><span>Evaluate the creation and tracking of customer requests.</span></p></li><li><p><span>Identify opportunities to improve the user interface.</span></p></li><li><p><span>Evaluate the clarity of the integrated user manual.</span></p></li></ul><h2><span>3. Testing Environment</span></h2>
Parameter | Description
-- | --
Application | Brevetto
Version specified in protocol | 0.6.0
Environment specified in protocol | Local
Frontend URL | http://localhost:3000
Browser | Google Chrome
Evaluation type | Simulated usability evaluation
Number of simulated participants | 2
User profiles | Administrative personnel and customer
Evaluation method | Task-based usability assessment

<h3><span>Proposed interface adjustments</span></h3><ol start="1"><li><p><span>Provide a short explanation next to the AI confidence indicator.</span></p></li><li><p><span>Use a more descriptive label for the human validation section.</span></p></li><li><p><span>Improve the visual hierarchy of the customer request menu.</span></p></li><li><p><span>Highlight the filing number after a successful document submission.</span></p></li><li><p><span>Include clearer descriptions of the different customer portal options.</span></p></li></ol><p><span>These are proposed changes, not verified code modifications.</span></p><h2><span>11. Conclusions</span></h2><p><span>The simulated evaluation suggests that Brevetto provides understandable workflows for its main user profiles.</span></p><p><span>The document registration and manual consultation processes present relatively straightforward interactions in the constructed scenarios.</span></p><p><span>The most important usability opportunities concern AI-assisted document validation and customer request navigation.</span></p><p><span>The confidence threshold should be explained using accessible language so that administrative personnel can understand when a document requires human review.</span></p><p><span>The customer portal should also make its document submission confirmation and request management options more visible.</span></p><p><strong><span>Final conclusion:</span></strong><span> The simulated results provide a preliminary list of interface improvements that should be validated through actual usability sessions before being considered confirmed findings.</span></p><h2><span>12. Limitations</span></h2><p><span>This document uses fictional participant profiles and simulated measurements.</span></p><p><span>The following activities remain pending for empirical validation:</span></p><ul><li><p><span>Recruitment of actual representative users.</span></p></li><li><p><span>Execution of the seven usability tasks.</span></p></li><li><p><span>Recording of actual task completion times.</span></p></li><li><p><span>Collection of participant feedback.</span></p></li><li><p><span>Verification of Gemini classification responses.</span></p></li><li><p><span>Collection of consent and session evidence.</span></p></li><li><p><span>Confirmation of the proposed usability hypotheses.</span></p></li></ul><p><span>The results should be replaced or supplemented with actual observations when the sessions are conducted.</span></p><h2><span>13. References</span></h2><ul><li><p><span>Sprint 2 – Usability Testing Protocol.</span></p></li><li><p><span>Sprint 3 – Usability Testing Registration Sheet.</span></p></li><li><p><span>Brevetto source code repository.</span></p></li><li><p><span>Sprint 3 – Product Final Master Document.</span></p></li></ul><!--EndFragment-->
</body>
</html># Usability Testing Results – Sprint 3

## 1. Introduction

This document presents a simulated usability evaluation of the Brevetto platform, based on the usability testing protocol prepared during Sprint 2.

The evaluation focuses on the main workflows available to administrative personnel and customers.

**Data classification:** The participant profiles, task measurements, observations, satisfaction scores, and results below are fictional values created for an academic simulation. No real participant sessions were conducted and these values must not be interpreted as empirical evidence.

## 2. Testing Objectives

The main objectives are:

- Evaluate the ease of use of the Brevetto platform.
- Identify difficulties when registering documents.
- Evaluate the understanding of AI-assisted classification.
- Analyze the customer document submission process.
- Evaluate the creation and tracking of customer requests.
- Identify opportunities to improve the user interface.
- Evaluate the clarity of the integrated user manual.

## 3. Testing Environment

| Parameter | Description |
|---|---|
| Application | Brevetto |
| Version specified in protocol | 0.6.0 |
| Environment specified in protocol | Local |
| Frontend URL | http://localhost:3000/ |
| Browser | Google Chrome |
| Evaluation type | Simulated usability evaluation |
| Number of simulated participants | 2 |
| User profiles | Administrative personnel and customer |
| Evaluation method | Task-based usability assessment |

The original protocol requires Docker services, the local application, test PDF files, and the Gemini API configuration.

These environmental conditions have not been independently verified for this simulation.

## 4. Simulated Participant Profiles

### P1 – Administrative Personnel

| Attribute | Simulated profile |
|---|---|
| Participant ID | P1 |
| Role | Administrative personnel |
| Age range | 25–35 |
| Occupation | Administrative assistant |
| Digital experience | Medium |
| Computer usage | Daily |
| Document management experience | Medium |
| Previous experience with Brevetto | No |

**Profile description:**

P1 represents an administrative employee who regularly works with digital documents, office applications, and contract-related information.

### P2 – Customer

| Attribute | Simulated profile |
|---|---|
| Participant ID | P2 |
| Role | Customer / Tenant |
| Age range | 36–50 |
| Occupation | Small business owner |
| Digital experience | Basic to medium |
| Computer usage | Weekly |
| Document management experience | Low |
| Previous experience with Brevetto | No |

**Profile description:**

P2 represents a customer who needs to submit documents, access contract information, and report problems through the customer portal.

## 5. Simulated Task Execution Results

The following measurements are illustrative values, not actual recorded execution times.

### 5.1 Participant P1 – Administrative Personnel

| Task | Description | Result | Time | Errors | Help |
|---|---|---|---|---|---|
| UT-01 | Register a document | Success alone | 2 min 15 s | 1 | 0 |
| UT-02 | Validate an AI-suggested document | Success with help | 3 min 40 s | 2 | 1 |
| UT-05 | Handle a customer request | Success alone | 2 min 50 s | 1 | 0 |
| UT-06 | Use the user manual | Success alone | 1 min 35 s | 0 | 0 |

#### Simulated observations

**UT-01 – Document Registration**

The simulated user identifies the document registration option and completes the registration process. A brief hesitation occurs when selecting the document type.

**UT-02 – AI Validation**

The user understands that the document requires human review but initially has difficulty interpreting the confidence percentage and the 85% threshold.

A brief explanation helps clarify the validation process.

**UT-05 – Customer Request Management**

The user locates the customer requests section and completes the simulated assignment and response workflow.

**UT-06 – User Manual**

The user locates the help section and identifies the information needed without assistance.

### 5.2 Participant P2 – Customer

| Task | Description | Result | Time | Errors | Help |
|---|---|---|---|---|---|
| UT-03 | Submit a document through the portal | Success alone | 3 min 10 s | 1 | 0 |
| UT-04 | Create a request and check its status | Success with help | 4 min 20 s | 2 | 1 |
| UT-06 | Use the user manual | Success alone | 2 min 05 s | 0 | 0 |

#### Simulated observations

**UT-03 – Document Submission**

The simulated customer completes the document submission process using the contract number and NIT provided in the exercise.

The main difficulty is identifying where the submission confirmation is displayed.

**UT-04 – Customer Request**

The user initially looks for a conventional support option instead of the section named "Requerimientos".

After a brief orientation, the user creates a request and locates its status.

**UT-06 – User Manual**

The user finds the help section and identifies the instructions related to customer portal functionality.

## 6. Simulated AI Classification Results

The following values illustrate possible document classification outcomes based on the application workflow. They are not actual Gemini responses.

| Document | Expected classification | Simulated confidence | Simulated status |
|---|---|---:|---|
| prueba-poliza.pdf | Póliza de cumplimiento | 96% | PROCESADO |
| prueba-poliza-contrato-desconocido.pdf | Póliza | 90% | REQUIERE_REVISION |
| prueba-carta.pdf | Carta | 78% | REQUIERE_REVISION |
| certificado.pdf | Cámara de comercio | 94% | PROCESADO |

The application uses an AI confidence threshold of 85%.

Documents below the threshold require human review. Documents that reference an unknown contract may also require human validation even when the classification confidence is higher.

This distinction is important because confidence in document classification does not guarantee that the associated contract exists.

## 7. Satisfaction Results

The original usability protocol uses a scale from 1 to 5, where:

1 = Very difficult  
2 = Difficult  
3 = Neutral  
4 = Easy  
5 = Very easy

| Participant | Simulated satisfaction score |
|---|---:|
| P1 – Administrative personnel | 4/5 |
| P2 – Customer | 4/5 |
| Average | 4/5 |

### Interpretation

The simulated scores indicate a generally positive perception of the platform.

The main opportunities for improvement are related to terminology, navigation, and the interpretation of AI classification information.

## 8. Consolidated Task Results

| Task | Participant | Result | Time | Errors | Help |
|---|---|---|---|---|---|
| UT-01 | P1 | Success alone | 2:15 | 1 | 0 |
| UT-02 | P1 | Success with help | 3:40 | 2 | 1 |
| UT-03 | P2 | Success alone | 3:10 | 1 | 0 |
| UT-04 | P2 | Success with help | 4:20 | 2 | 1 |
| UT-05 | P1 | Success alone | 2:50 | 1 | 0 |
| UT-06 | P1 | Success alone | 1:35 | 0 | 0 |
| UT-06 | P2 | Success alone | 2:05 | 0 | 0 |

### Summary of the simulated results

- Total simulated task executions: 7.
- Successful executions without assistance: 5.
- Successful executions with assistance: 2.
- Failed executions: 0.
- Blocked executions: 0.
- Average satisfaction: 4/5.

These figures describe only the constructed simulation.

## 9. Usability Hypotheses

The following table evaluates the hypotheses from the original testing protocol within the simulated scenario.

| ID | Hypothesis | Simulated assessment |
|---|---|---|
| H-A | The label "Validación HITL" is difficult to understand. | Supported |
| H-B | Customers have difficulty finding code-based login. | No indication of difficulty |
| H-C | Customers confuse public document submission with Mi Portal. | Partially supported |
| H-D | "Requerimientos" is not an intuitive label for reporting problems. | Supported |
| H-E | The expression "85% threshold" is technical terminology. | Supported |

**Important:** These assessments are illustrative and do not confirm or reject the hypotheses using real user evidence.

## 10. Identified Improvement Opportunities

Based on the simulated observations, the following improvements are recommended.

| ID | Improvement | Priority |
|---|---|---|
| IMP-01 | Add a brief explanation of the AI confidence percentage. | High |
| IMP-02 | Improve the description of the Human-in-the-Loop validation section. | High |
| IMP-03 | Make the customer request section easier to identify. | Medium |
| IMP-04 | Improve the visibility of the document submission confirmation. | Medium |
| IMP-05 | Add clearer navigation between the public portal and Mi Portal. | Medium |

### Proposed interface adjustments

1. Provide a short explanation next to the AI confidence indicator.
2. Use a more descriptive label for the human validation section.
3. Improve the visual hierarchy of the customer request menu.
4. Highlight the filing number after a successful document submission.
5. Include clearer descriptions of the different customer portal options.

These are proposed changes, not verified code modifications.

## 11. Conclusions

The simulated evaluation suggests that Brevetto provides understandable workflows for its main user profiles.

The document registration and manual consultation processes present relatively straightforward interactions in the constructed scenarios.

The most important usability opportunities concern AI-assisted document validation and customer request navigation.

The confidence threshold should be explained using accessible language so that administrative personnel can understand when a document requires human review.

The customer portal should also make its document submission confirmation and request management options more visible.

**Final conclusion:** The simulated results provide a preliminary list of interface improvements that should be validated through actual usability sessions before being considered confirmed findings.

## 12. Limitations

This document uses fictional participant profiles and simulated measurements.

The following activities remain pending for empirical validation:

- Recruitment of actual representative users.
- Execution of the seven usability tasks.
- Recording of actual task completion times.
- Collection of participant feedback.
- Verification of Gemini classification responses.
- Collection of consent and session evidence.
- Confirmation of the proposed usability hypotheses.

The results should be replaced or supplemented with actual observations when the sessions are conducted.

## 13. References

- Sprint 2 – Usability Testing Protocol.
- Sprint 3 – Usability Testing Registration Sheet.
- Brevetto source code repository.
- Sprint 3 – Product Final Master Document.