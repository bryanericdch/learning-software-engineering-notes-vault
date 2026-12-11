Your approved system relies on AI-generated medical practice questions. During development, your AI developer discovers that the model frequently generates medically incorrect questions. Your documentation already describes the AI as a reliable quiz generator. You have three weeks before the prototype presentation. One member suggests ignoring the errors because the panel might not notice. Another suggests replacing the entire AI implementation.
**How would you assess the situation, coordinate your team, determine an appropriate solution and protect the project's quality and schedule?**

We will assess whether what and how large would our entire system could change if we replace the entire AI implementation. As the one who is accountable for the entire project, I would disregard and will not tolerate ignorance on the errors as it will compromise our project quality and accuracy. An entire week would be going on that study of replacing the entire AI implementation, half of it would be assessing changes. If the impact is large, I suggest to train our own AI model focused on the medical field. If low, then we can spend half of that week to restructure our AI implementation. 



## What you did right
**A. You demonstrated professional integrity**
	`I would disregard and will not tolerate ignorance on the errors as it will compromise our project quality and accuracy.`
You correctly rejected the suggestion to conceal known errors.

This demonstrates accountability, quality management, professional ethics and concern for the intended users.

In a medical education system, inaccurate AI-generated information could negatively affect students' understanding. Even if the application is not used for actual diagnosis, correctness remains essential.

**B. You applied impact analysis**
	`We will assess whether what and how large would our entire system could change if we replace the entire AI implementation.`
This is particularly encouraging because impact assessment was one of your identified weaknesses in Module 1.

You now recognize that replacing a technical component can affect the entire system.

![[Pasted image 20261201172138.png]]

**C. You allocated time for investigation**
Rather than immediately replacing the AI, you reserved time to evaluate the consequences.

This demonstrates more structured planning than your initial Module 1 responses.


## Your mistakes
#### Mistake 1 — Assessing the impact before identifying the root cause
You immediately focused on the possibility of replacing the AI implementation.

However, you haven't established why the AI produces incorrect questions.
Possible causes include:

| Potential root cause          | Possible corrective action                     |
| ----------------------------- | ---------------------------------------------- |
| Inadequate prompts            | Improve prompt design                          |
| Unreliable learning materials | Use qualified, verified sources                |
| Lack of relevant context      | Introduce retrieval-augmented generation (RAG) |
| Unsuitable AI model           | Evaluate alternative models                    |
| No validation mechanism       | Introduce instructor review                    |
| Errors in application logic   | Debug the AI integration                       |
Replacing the entire implementation may be unnecessary if the problem can be corrected through a smaller intervention.

**Diagnose first. Replace only when justified**


#### Mistake 2 — Training your own AI model may introduce greater complexity
`If the impact is large, I suggest to train our own AI model focused on the medical field.`

This is the biggest technical concern in your answer.

Training a custom model is not automatically a safer or easier alternative to replacing an existing model.

It may require substantial datasets, computing resources, specialized AI knowledge, development time, evaluation and qualified medical supervision.

Consider the following options before committing.![[Pasted image 20261201172621.png]]


### Understanding three possible AI approaches

| Approach              | Description                                                                     |
| --------------------- | ------------------------------------------------------------------------------- |
| RAG                   | Provides relevant reference material to an existing AI model during generation. |
| Fine-tuning           | Further trains an existing model using specialized examples.                    |
| Training from scratch | Creates model parameters through an extensive training process.                 |
For a student capstone with three weeks remaining, improving an existing implementation, using trusted source materials, introducing human verification, or evaluating alternative pretrained models would generally be more practical starting points.

None of these methods automatically guarantees medical correctness.


#### Mistake 3 — No measurable quality criteria
You correctly identified inaccurate questions as unacceptable, but you did not explain how the team would determine whether its revised implementation was sufficiently improved.

You need a testing strategy.

For example:

| Evaluation criterion | What to examine                                      |
| -------------------- | ---------------------------------------------------- |
| Factual correctness  | Are the medical statements accurate?                 |
| Answer correctness   | Does the selected correct answer match the question? |
| Relevance            | Does the question align with the learning material?  |
| Clarity              | Is the question understandable and unambiguous?      |
| Source grounding     | Is the question supported by approved references?    |

Qualified instructors or subject-matter experts should help establish the acceptance criteria.


#### Mistake 4 — The documentation also requires immediate correction
Your documentation already claims that the AI is a reliable quiz generator.

Since the team has discovered evidence contradicting that claim, you should revise it to accurately reflect the current system's limitations.

Don't wait until the technical problem is fixed before correcting unsupported statements.


## A better approach
![[Pasted image 20261201173900.png]]


**Proposed three-week recovery plan**
![[Pasted image 20261201174006.png]]


### What a 10/10 answer could look like
I would classify the inaccurate medical questions as a critical quality issue and reject any suggestion to conceal them.

I would assign our technical members to investigate the root cause and evaluate possible corrective approaches before committing to a full replacement. We would assess each option based on accuracy, implementation complexity, cost, available data and schedule impact.

I would establish a decision checkpoint by the end of the first week and select the most feasible approach supported by testing evidence.

Our documentation members would immediately revise unsupported claims, while our researchers coordinate with qualified medical instructors to establish appropriate validation criteria.

We would reserve the remaining two weeks for implementation, integration, testing and presentation preparation. If we cannot meet the quality criteria, I would consult our adviser and revise the scope rather than conceal the limitations.


**Lesson to remember: The most advanced technical solution is not necessarily the most appropriate solution.**





[[ITE 401 - M02]]
#project-management #situational-exercise #assessment #LesssonsToRemember 