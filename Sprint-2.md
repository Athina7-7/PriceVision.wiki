# 1. Business Case  
###  Business Case – Sprint 2 – PriceVision

> **Integrative Project 2 · EAFIT University**  
> Client: SICO Software 360  
> Team: Athina (SM) · Anyela (UX) · Jerónimo (QA) · Paulina (Frontend) · Gabriel (Dev)

This document corresponds to the **second version of the Business Case** for PriceVision, a web-based predictive module for real estate and construction projects, developed as a complement to the SICO Software 360 CRM. According to the Sprint 2 master document, only sections **4. Finance** and **5. Risks** are developed.

---

## 4. Finance

### Pre-Operation Budget

A global budget is prepared for the execution of the project until the product is brought to market, considering categories such as personnel, equipment, licenses and digital assets, transportation, intellectual property registration, and advertising. The values are expressed in Colombian pesos (COP) and cover the four-month horizon of Integrative Project 2 (Sprints 0 to 3).

> **Important note:** this budget reflects the *estimated market cost* to bring the product to market. During the academic project, personnel is considered a contribution from the student team (no real cash outflow), and most licenses are obtained for free through **GitHub Student Developer Pack**, **Azure for Students**, and **Microsoft Imagine Academy**. This calculation is documented to estimate the real commercialization cost.

| ITEMS | UNIT | UNIT COST (COP) | QUANTITY | SUBTOTAL (COP) | OBSERVATION |
|---|---|---|---|---|---|
| **PERSONNEL** | | | | | |
| Scrum Master (Athina) | Hour | 25,000 | 120 | **3,000,000** | Student contribution |
| Backend Developer (Gabriel) | Hour | 30,000 | 180 | **5,400,000** | Student contribution |
| Frontend Developer (Paulina) | Hour | 30,000 | 180 | **5,400,000** | Student contribution |
| UX Designer (Anyela) | Hour | 28,000 | 60 | **1,680,000** | Student contribution |
| QA / Tester (Jerónimo) | Hour | 25,000 | 80 | **2,000,000** | Student contribution |
| **EQUIPMENT** | | | | | |
| Team personal computers | Unit | 0 | 5 | **0** | Owned by team members |
| **LICENSES / DIGITAL ASSETS** | | | | | |
| Azure for Students (USD 100 credits) | 4-month period | 0 | 1 | **0** | Free academic plan |
| GitHub Student Developer Pack | 4-month period | 0 | 1 | **0** | Repository + Copilot + Projects |
| Visual Studio Community / Cursor | License | 0 | 5 | **0** | Free for academic use |
| SQL Server Developer Edition | License | 0 | 1 | **0** | Free for development |
| Figma (Education plan) | 4-month period | 0 | 1 | **0** | Free academic plan |
| Web domain (.co) | Year | 60,000 | 1 | **60,000** | For demo deployment |
| **TRANSPORTATION** | | | | | |
| Visits to SICO 360 client | Trip | 15,000 | 6 | **90,000** | Public transport / app |
| Usability testing with users | Trip | 12,000 | 5 | **60,000** | Sprint 3 |
| **INTELLECTUAL PROPERTY REGISTRATION** | | | | | |
| Software registration (DNDA Colombia) | Procedure | 60,000 | 1 | **60,000** | Software support (optional) |
| **ADVERTISING** | | | | | |
| Brand material design | Package | 0 | 1 | **0** | Created by the team (Anyela) |
| Pilot digital advertising (LinkedIn / Meta) | Month | 100,000 | 1 | **100,000** | Only if pilot is validated |
| Refreshments for presentations | Presentation | 30,000 | 4 | **120,000** | For client sessions |
| | | | | | |
| **TOTAL ACTUAL CASH OUTFLOW** | | | | **COP $490,000** | Effective project costs |
| **TOTAL ESTIMATED MARKET COST** | | | | **COP $17,970,000** | Includes personnel at market rates |

> Once the above table is completed, the budget for developing the product to bring it to market is established; this is when operations begin.

---

### Operating Budget

Once the budget for developing the product is established, the cost of its distribution, sale, and use is estimated. Fixed and variable costs are projected to sustain operations **once the product is commercialized**.

#### Fixed Costs

Costs that remain independent of the number of products or clients. Their approximate monthly value is estimated.

| Item | Monthly Value (COP) |
|---|---:|
| Cloud hosting and database (Azure basic tier) | 250,000 |
| Domain, SSL certificate, and corporate email | 40,000 |
| Maintenance and retraining of predictive models | 300,000 |
| AI services for prediction (compute / API) | 150,000 |
| Base digital marketing (SEO and content) | 200,000 |
| Accounting and administrative services | 250,000 |
| Technical support (partial) | 600,000 |
| **TOTAL monthly fixed costs** | **COP $1,790,000** |

#### Variable Costs

Costs associated with the number of products or clients.

| Item | Value per unit or client (COP) |
|---|---|
| Compute usage for predictions | 800 per prediction |
| Storage per active project | 2,500 per project-month |
| Specialized support per client | 25,000 per client-month |
| Onboarding and training of a new client | 150,000 per client |
| Sales commission (external sales) | 10% of the monthly plan |
| Report exports (PDF / Excel) | 100 per report |

> **Preliminary break-even analysis:** assuming a base plan of **COP $250,000** per client per month and an average variable cost of **COP $40,000** per client, the contribution margin per client is **COP $210,000**. With monthly fixed costs of **COP $1,790,000**, approximately **9 active clients** are required to cover monthly operations.

---

## 5. Risks

### Risk Inventory

Potential risks associated with the development and operation of the project are identified, grouped into technical, market, human resources, scope, external, security, and legal/regulatory categories.

| Code | Risk | Description |
|---|---|---|
| **R1** | Server or database failure | Service interruption due to failure of the development server or SQL Server, affecting access to the MVP during presentations or client usage. |
| **R2** | Insufficient predictive model quality | Cost and resource prediction models produce high error results (>20%) due to lack of representative historical data from the Colombian real estate market. |
| **R3** | Scope change requested by SICO 360 | The client requests major modifications to EVM metrics or functionalities after Sprint 2, impacting the schedule. |
| **R4** | Loss of a team member | Absence or withdrawal of a team member (Athina, Anyela, Jerónimo, Paulina, or Gabriel), causing delays due to academic workload, health, or other personal reasons. |
| **R5** | Unresolved critical bugs (BUG-01/02/03) | Errors detected in Sprint 1 (allows area = 0, lack of warnings for very high costs, prediction response time > 5 s) persist in Sprint 2. |
| **R6** | Low adoption by end users | Target Project Managers and CFOs do not find the interface intuitive or do not trust the predictions, affecting the pilot. |
| **R7** | Future integration with SICO 360 not feasible | The API or architecture of the SICO 360 CRM imposes unforeseen constraints that hinder future integration. |
| **R8** | Client data leakage or exposure | Security vulnerability exposing sensitive real estate project information stored in the database. |
| **R9** | Extreme price volatility in the sector | Sudden changes in the materials market (cement, steel, labor) invalidate the data used to train the model. |
| **R10** | Performance issues under load | The application does not respond adequately when multiple users register projects or request predictions simultaneously. |
| **R11** | Dependency on third-party tools | Changes in pricing or policies of GitHub, Azure, Figma, or key libraries affect operations or project costs. |
| **R12** | Non-compliance with data protection law | Handling of financial and project data does not comply with Law 1581 of 2012 (habeas data) in Colombia. |

---

### Probability and Impact Matrix

The identified risks are positioned in the following matrix, which crosses the probability of occurrence with the severity of impact. Each risk code appears in the corresponding cell; the risk level is indicated with emojis (🟩 Minimum/Low · 🟨 Moderate · 🟧 High · 🟥 Extreme).

|  | Negligible | Marginal | Moderate | Critical | Catastrophic |
|---|---|---|---|---|---|
| **Certain** | 🟩 Low | 🟨 Moderate | 🟧 High | 🟥 Extreme | 🟥 Extreme |
| **Very Likely** | 🟩 Minimum | 🟩 Low | 🟨 Moderate<br>**R5 · R9** | 🟨 Moderate | 🟥 Extreme |
| **Possible** | 🟩 Minimum | 🟩 Low | 🟨 Moderate<br>**R3 · R10** | 🟨 Moderate<br>**R2 · R6** | 🟧 High |
| **Unlikely** | 🟩 Minimum | 🟩 Low<br>**R11** | 🟩 Low<br>**R1** | 🟨 Moderate<br>**R4 · R7** | 🟧 High |
| **Rare** | 🟩 Minimum | 🟩 Minimum | 🟩 Low | 🟨 Moderate<br>**R12** | 🟧 High<br>**R8** |

> Vertical axis: **PROBABILITY** · Horizontal axis: **IMPACT**

**Prioritized risks:**

- **R8 (High):** client data leakage or exposure. Low probability but catastrophic impact; requires security controls from the design stage.
- **R2 and R6 (Moderate with critical impact):** predictive model quality and end-user adoption. These are the two core product risks and are addressed in Sprint 2 through automated testing and the usability testing protocol.
- **R5 and R9 (Very Likely):** bugs carried over from Sprint 1 and price volatility. R5 is addressed through prioritized technical debt; R9 is accepted and documented.

---
### RACI Matrix

The RACI matrix (**R**: Responsible, **A**: Accountable, **C**: Consulted, **I**: Informed) is used to establish the level of involvement of project members in risk management activities, including the Product Owner and the Stakeholder (SICO Software 360).

| Risk Management Activity | Product Owner (PO) | Scrum Master (SM) | Tech Lead (TL) | Dev Team | Stakeholder (SICO) |
|---|:---:|:---:|:---:|:---:|:---:|
| 1. Identify risks | **A** | **R** | C | C | I |
| 2. Analyze probability and impact | **A** | **R** | C | I | C |
| 3. Define mitigation strategies | **A** | C | **R** | C | I |
| 4. Implement technical controls | I | C | **A** | **R** | I |
| 5. Monitor risks during the sprint | C | **R** | **A** | I | I |
| 6. Communicate risk occurrence | **A** | **R** | C | I | I |
| 7. Escalate risks to the client | **R** | C | C | I | I |
| 8. Validate mitigation effectiveness | **A** | **R** | C | C | C |
| 9. Update the risk register | I | **R** | C | I | I |
| 10. Close resolved risks | **A** | **R** | C | I | I |

---

### Mitigation Strategies

After identifying and analyzing the risks associated with the project, at least one strategy is defined to mitigate or contain each of them. The strategies are aligned with the responsible roles, appropriate to the probability, and effective relative to the impact of each risk. The response types considered are: **Avoid** (eliminate the cause), **Mitigate** (reduce probability or impact), **Transfer** (shift the impact to a third party), and **Accept** (consciously assume the risk).

| Code | Risk | Level | Type | Mitigation Strategy |
|---|---|---|---|---|
| **R1** | Server or database failure | Low | Mitigate | Configure daily automatic SQL Server backups, maintain a local backup environment, and document a rapid deployment procedure. **Responsible:** Tech Lead. |
| **R2** | Insufficient predictive model quality | Moderate | Mitigate | Complement the dataset with public sources (DANE, Camacol), establish a minimum error threshold (MAPE ≤ 15%), display confidence intervals to the user, and review results with SICO 360 before Sprint 3. |
| **R3** | Scope change requested by SICO 360 | Moderate | Mitigate | Formalize Sprint 2 scope in a signed document, use the GitHub Projects backlog as the single source of truth, and require new user stories for any unplanned changes. |
| **R4** | Loss of a team member | Moderate | Mitigate | Document code in the repository, maintain pair programming for critical features, avoid single points of knowledge, and ensure at least two people understand each module. |
| **R5** | Unresolved critical bugs (BUG-01/02/03) | Moderate | Mitigate | Assign the 3 bugs as priority tasks in Sprint 2, cover them with automated tests (happy path and alternative flows), and block merges if tests fail in pull requests. |
| **R6** | Low adoption by end users | Moderate | Mitigate | Conduct planned usability tests in Sprint 2 with 5 real users (Project Managers and CFOs), iterate the design based on findings, and prepare an in-app guided tutorial. |
| **R7** | Future integration with SICO 360 not feasible | Moderate | Mitigate | Maintain a decoupled modular architecture (Predictive Analytics, Cost & EVM), document REST contracts, and validate data exchange formats with SICO before the end of Sprint 2. |
| **R8** | Client data leakage or exposure | High | Mitigate | Encrypt communications using HTTPS, implement JWT-based authentication, hash passwords, enforce role-based database privileges, and conduct a security review before deployment. |
| **R9** | Extreme price volatility in the sector | Moderate | Accept | Explicitly state the data cutoff date used by the model, include a disclaimer in reports, and plan quarterly retraining. External uncontrollable risk. |
| **R10** | Performance issues under load | Moderate | Mitigate | Include automated performance tests in Sprint 2 (response time ≤ 3 s), optimize SQL queries with indexing, and cache recent prediction results. |
| **R11** | Dependency on third-party tools | Low | Transfer | Use free or academic plans when possible, maintain an inventory of alternatives (GitLab, Contabo), and isolate business logic from third-party SDKs. |
| **R12** | Non-compliance with data protection law | Moderate | Mitigate | Publish a data processing policy aligned with Law 1581 of 2012, register the database with the SIC if applicable, and obtain explicit user consent when creating a project. |


# 2. Usability Testing Protocol

## Task 1: Enter Project Data

### Heuristic 1: Visibility of System Status

**Hypothesis**

If the system shows status indicators (loader, success/error message) immediately after an action, then users will correctly recognize the system state without repeating actions.

**Questions**
- Does the user identify when the system is processing information?
- Does the user recognize when the action has been successfully completed?

**Measurable Criteria**

- **State recognition time:** Time it takes for the user to recognize the system state, measured from clicking “save” until identification, during data entry, with an acceptable value of ≤ 3 seconds.

- **Correct state recognition:** Correct identification of the system state, observing whether the user distinguishes between loading and completion after executing the action, with an acceptable value of ≥ 90% of users.

---

### Heuristic 2: Match with the Real World

**Hypothesis**

If the form terms match the user’s language (e.g., area, cost, location), then users will complete the form without assistance.

**Questions**
- Does the user understand the fields without help?
- Do the terms match their experience?

**Measurable Criteria**

- **Field comprehension:** Number of fields correctly completed without assistance during form filling, with an acceptable value of ≥ 85% of users.

- **Number of doubts:** Count of questions asked by the user during the task, with an acceptable value of ≤ 2 questions.

---

## Test Case: TC-01

**Evaluated heuristics:**
- Visibility of system status  
- Match with the real world  

**Objective**

Evaluate whether the user understands the form and receives appropriate feedback when entering data.

**Steps:**
- The user accesses the form  
- Enters project data  
- Saves the information  

**Expected Result**
- Understands the fields without assistance  
- Recognizes the system state without confusion  
- Does not repeat actions  

**Related User Stories**
- Story 1 – Basic project data entry  
- Story 2 – Advanced data validation  

---

### Heuristic 5: Error Prevention

**Hypothesis**

If the system validates data in real time, then it will reduce input errors before submission.

**Questions**
- Are errors prevented before they occur?
- Are clear messages displayed?

**Measurable Criteria**

- **Errors prevented:** Number of errors blocked before submission during incorrect data entry, with an acceptable value of ≥ 80%.

- **Critical errors:** Count of errors that allow incorrect progression during the task, with an acceptable value of ≤ 1.

---

## Test Case: TC-02

**Evaluated heuristic:**
- Error prevention  

**Objective**

Evaluate whether the system prevents errors during data entry.

**Steps**
- User enters incorrect data  
- Attempts to save  

**Expected Result**
- The system blocks errors  
- Displays clear messages  

**Related User Stories**
- Story 2 – Advanced data validation  

---

## Task 2: Generate Cost Projection

### Heuristic 3: User Control and Freedom

**Hypothesis**

If the system allows easy editing or cancellation, then the user will correct errors without losing the workflow.

**Questions**
- Can the user easily edit?
- Can they cancel or restart?

**Measurable Criteria**

- **Correction time:** Time it takes for the user to correct an error, measured from detection to correction during editing, with an acceptable value of ≤ 30 seconds.

- **Correction without assistance:** Users who correct errors without external intervention during the task, with an acceptable value of ≥ 85%.

### Heuristic 7: Flexibility and Efficiency

**Hypothesis:**

If the workflow is simple, the user will generate the projection quickly.

**Questions**
- Does the user generate the projection quickly?
- Are there unnecessary steps?

**Measurable Criteria**

- **Total time:** Time from start to generation, measured during execution, with an acceptable value of ≤ 2 minutes.

- **Number of steps:** Count of interactions required during the task, with an acceptable value of ≤ 4 steps.

---

### Test Case: TC-03

**Evaluated heuristics:**
- User control  
- Efficiency  

**Objective**

Evaluate speed and control in generating projections.

**Steps**
- User generates a projection  
- Modifies data  
- Runs it again  

**Expected Result**
- Can edit without issues  
- Fast and clear workflow  

**Related User Stories**
- Story 3 – Resource prediction  
- Story 11 – Comparative scenarios  

---

## Task 3: Analyze Results Dashboard

### Heuristic: Recognition Rather Than Recall

**Hypothesis**

If the dashboard presents clear visual elements (charts, indicators), then users will correctly interpret the results without needing to recall prior instructions.

**Questions**
- Does the user correctly identify charts and indicators?
- Can they explain the relevant information without help?

**Measurable Criteria**

- **Interpretation time:** Time from when the user views the dashboard until they explain the results, measured upon accessing the dashboard, with an acceptable value of ≤ 15 seconds.

- **Correct interpretation:** Percentage of users who correctly explain the results after viewing the dashboard, with an acceptable value of ≥ 85%.

---

### Heuristic: Aesthetic and Minimalist Design

**Hypothesis**

If the dashboard design is clean and organized, then users will find key information quickly without distractions.

**Questions**
- Does the user find key information quickly?
- Do they perceive the design as clear?

**Measurable Criteria**

- **Information search time:** Time from when a data point is requested until the user finds it, measured during dashboard exploration, with an acceptable value of ≤ 8 seconds.

- **Clarity perception:** Clarity rating on a Likert scale (1–5) at the end of the task, with an acceptable value of ≥ 4.

---

### Test Case: TC-04

**Heuristics:** Recognition + Design  

**Objective**

Evaluate interpretation and visual clarity.

**Steps**
- View dashboard  
- Explain results  
- Find a key data point  

**Expected Result**
- Interprets without assistance  
- Finds information quickly  

**Related User Stories**
- Story 5 – Dashboard  
- Story 8 – Deviations  
- Story 20 – Executive report  

---

## Task 4: Correct Errors

### Heuristic: Help Users Recognize, Diagnose, and Recover from Errors

**Hypothesis**

If error messages clearly describe the problem and the action to take, then users will identify and correct errors without assistance.

**Questions**
- Does the user understand the error message without help?
- Can they identify what needs to be corrected?

**Measurable Criteria**

- **Comprehension time:** Time until the user explains the error after the message appears, with an acceptable value of ≤ 5 seconds.

- **Correct error identification:** Percentage of users who correctly describe which field or data is incorrect after reading the message, with an acceptable value of ≥ 85%.

---

### Heuristic: Consistency and Standards

**Hypothesis**

If interface elements maintain consistent behavior, then users will correct errors without additional confusion.

**Questions**
- Does the user easily recognize where to correct the error?
- Do elements behave consistently across different screens?

**Measurable Criteria**

- **Confusion errors:** Count of additional errors caused by misinterpretation during correction, with an acceptable value of ≤ 2.

- **Correction time:** Time from when the user identifies the error until they correct it, measured during the task, with an acceptable value of ≤ 30 seconds.

---

## Test Case: TC-05

**Heuristics:** Error + Consistency  

**Objective**

Evaluate understanding and correction of errors.

**Steps**
- Enter incorrect data  
- Observe the message  
- Correct the error  

**Expected Result**
- The user understands the error  
- Corrects it without difficulty or confusion  

**Related User Stories**
- Story 2 – Data validation  
- Story 14 – Influential variables  

---

## Task 5: Access Help or Support

### Heuristic: Help and Documentation

**Hypothesis**

If help is available within the task context and clearly explains how to solve the problem, then users will be able to resolve their doubts without leaving the workflow.

**Questions**
- Does the user find help from the interface where they have the doubt?
- Does the provided information allow them to solve the problem?

**Measurable Criteria**

- **Time to access help:** Time from when the user verbalizes the doubt until they open the help section, measured during task execution, with an acceptable value of ≤ 10 seconds.

- **Issue resolution:** Percentage of users who solve the problem using only the system’s help after consulting it, with an acceptable value of ≥ 80%.

---

## Test Case: TC-06

**Heuristic:** Help  

**Objective**

Evaluate access to and effectiveness of help.

**Steps**
- User encounters a doubt  
- Searches for help  
- Applies the solution  

**Expected Result**
- Finds help quickly  
- Resolves the issue without external support  

**Related User Stories**
- Story 1 – Registration  
- Story 5 – Dashboard  

# 3. Automated Tests

The system implements an automated testing strategy aimed at ensuring the quality, stability, and correct functioning of the API endpoints. These tests validate both the main flow (*happy path*) and alternative scenarios, including error cases.

## Test Table

| Functionality | Test Type | Justification |
|--------------|-----------|--------------|
| Project creation (`POST /api/projects`) | Scenarios (E2E) | Validates the complete project creation flow, including input validation and final system response. |
| Project creation with invalid data | Scenarios (E2E) | Verifies that the system correctly handles errors and returns `BadRequest` with appropriate messages. |
| Project listing (`GET /api/projects`) | Integration | Evaluates proper interaction between the endpoint and the persistence layer (repository). |
| Prediction creation (`POST /api/predictions`) | Integration | Validates communication between the predictive service and the repository, ensuring data is processed and stored correctly. |
| Prediction creation with invalid data | Scenarios | Ensures the system handles incorrect inputs without generating internal errors (`500`). |
| Get prediction by ID (`GET /api/predictions/{id}`) | Integration | Validates data retrieval from the database. |
| Query non-existent prediction | Scenarios | Verifies that the system correctly responds with `404 NotFound` when the resource does not exist. |
| Prediction listing (`GET /api/predictions`) | Integration | Ensures the endpoint returns a valid collection, even if it is empty. |
| Model training (`POST /api/predictions/train`) | Integration | Checks execution of the training service and its response. |
| Health endpoint (`GET /api/health`) | Unit | Verifies the basic correct functioning of the API (service availability). |


## Test Coverage

Each critical functionality is covered by at least:

- One main flow test (happy path)  
- One alternative or error flow test  

This ensures compliance with the coverage requirement defined in the specification.

## Technical Considerations

- The tests validate:
  - HTTP status codes (`200`, `400`, `404`)
  - Response structure
  - Exact error messages
- Internal errors (`500`) are avoided through pre-validation
- A contract-based approach is used, where the API must respond exactly as expected by the tests

## Validation Process

The process followed was iterative:

1. Run tests using:
   ```bash
   dotnet test

# 4. Evidence