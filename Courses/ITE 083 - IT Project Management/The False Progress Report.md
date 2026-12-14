Your team has an important adviser consultation in six days. The developer reports that the AI component is 90% complete, and your documentation member says the system design is finished. During an informal demonstration, you discover that the AI has not been tested on representative data, the backend cannot consume its results, and the manuscript describes features that are not implemented. Several members insist everything is nearly finished.
**As PM, how would you respond, verify the actual project status, assign corrective actions, establish acceptance criteria, and determine whether anything is ready for presentation?**
	`I would have to ask them for deliverables, verified outputs and see if every requirements has been satisfied. I would have to make them revise the manuscript and remove the features that are not implemented. Give the backend and AI to debug the problem, and have a working deliverable and criteria.`


### What you did right
#### A. You shifted toward evidence-based progress monitoring
	I would have to ask them for deliverables, verified outputs and see if every
	requirements has been satisfied.

You are no longer accepting subjective completion percentages as sufficient evidence of progress.
Instead, you are asking for:
- Actual deliverables
- Verified outputs
- Requirements compliance
- Working functionality

This represents significant improvement in your quality management approach.

#### B. You identified documentation inconsistencies
You correctly recognized that the manuscript and actual implementation should not contradict each other.

#### C. You delegated technical corrective actions
	Give the backend and AI to debug the problem.

Unlike some of your previous answers, you identified the relevant technical members who should investigate the integration issue.

That is appropriate delegation.


## Your mistakes
#### **Mistake 1 — Removing unimplemented features from the manuscript**
	Revise the manuscript and remove the features that are not implemented.

I would be careful with this decision.

There is a significant difference between:
- A proposed feature that has not yet been implemented.
- A feature that is no longer within the approved scope.
- A feature that is falsely described as completed.

Not all unimplemented features should be removed.

| Feature situation                               | Appropriate documentation action         |
| ----------------------------------------------- | ---------------------------------------- |
| Approved feature not yet implemented            | Retain and identify as pending           |
| Feature implemented but not verified            | Identify as implemented, testing pending |
| Feature rejected or formally removed from scope | Revise the relevant documentation        |
| Feature falsely described as functional         | Immediately correct the inaccurate claim |
Removing a required feature from documentation simply because it hasn’t been developed could conceal a scope deficiency.

If the feature is no longer feasible, evaluate its impact and obtain any necessary approval before modifying the project’s agreed scope.

#### **Mistake 2 — No investigation of the inaccurate progress reports**
You addressed the technical consequences, but not the cause of the inaccurate reporting.

The developer may genuinely believe the AI is 90% complete because most of the code has been written. The documentation member may believe that the design is complete because the required diagrams are finished.

The reports may reflect different interpretations of completion rather than intentional dishonesty.

As PM, you should establish a shared definition of completion before addressing individual accountability.
![[Pasted image 20261214135955.png]]

Don’t automatically assume that a member is lying. Determine whether your team has inconsistent reporting standards, inadequate verification, or an actual accountability problem.


#### **Mistake 3 — No concrete acceptance criteria**
You mentioned having a working deliverable and criteria, which is good.
However, you did not specify what the criteria would be.

For this scenario, an appropriate starting point would be:

| Deliverable              | Acceptance criteria                                                                 |
| ------------------------ | ----------------------------------------------------------------------------------- |
| AI component             | Tested on representative data against agreed performance requirements               |
| Backend integration      | Successfully receives and processes the AI output                                   |
| Integrated workflow      | Demonstrates the essential end-to-end functionality                                 |
| Manuscript               | Accurately reflects approved requirements, current design and implementation status |
| Technical demonstrations | Reproducible, with known limitations disclosed                                      |

#### **Mistake 4 — No schedule or presentation readiness decision**
The team has days remaining.

Your answer does not establish internal deadlines, progress checkpoints, or what happens if the critical issues cannot be resolved.

You should also distinguish between a **progress consultation** and a **final acceptance demonstration**.
Incomplete work can be presented during a progress consultation if its status and limitations are accurately disclosed.
![[Pasted image 20261214140555.png]]

### What a 10/10 answer could look like
I would conduct an immediate status audit and request actual demonstrations, test results and supporting documentation instead of relying on reported completion percentages.
I would identify the root causes of the inconsistent progress reports and establish a shared Definition of Done for the team.
I would assign the AI engineer to evaluate the model using representative data, the backend engineer to investigate the integration problem, and the documentation member to correct discrepancies between the approved requirements and current implementation.
I would establish measurable acceptance criteria, daily progress checkpoints and an integration review before the consultation.
As PM and QA coordinator, I would verify the essential deliverables with appropriate independent technical review.
Features that do not satisfy the criteria would remain marked as incomplete.
During the consultation, we would demonstrate verified functionality and transparently disclose unresolved issues and our recovery plan.


**Lesson to remember: Progress must be demonstrated through evidence, and project scope must not be altered merely to make incomplete work appear complete.**


-------------------
[[ITE 083 - M03]]
#project-management #situational-exercise #assessment 
