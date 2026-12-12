# CT-GenAI Sample Questions with Answers

20 worked practice questions for the **ISTQB Certified Tester Testing with Generative AI (CT-GenAI)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [CT-GenAI practice questions](https://www.savemycert.com/practice/istqb-testing-with-generative-ai/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide) on SaveMyCert.

## Question 1

*Introduction to Generative AI for Software Testing*

**A test team uses a tool in which domain experts write explicit if-then statements that decide whether a test result should be reported as a defect. Which type of AI BEST describes this tool?** Choose one.

- **a.** Deep learning
- **b.** Classical machine learning
- **c.** Symbolic AI
- **d.** Generative AI

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Deep learning trains neural networks that learn features from large datasets; the decision logic is learned, not written as explicit statements.
- **b** ❌ Classical machine learning learns its decision logic from prepared data and selected features during training; nobody writes the rules by hand.
- **c** ✅ Symbolic AI represents knowledge with symbols and logical rules written by people, which is exactly what expert-authored if-then statements are.
- **d** ❌ Generative AI uses deep learning to create new content such as text or code; it does not decide outcomes from hand-written rules.

**The concept.** Symbolic AI mimics human decision-making with knowledge encoded as symbols and logical rules.

**Why this is correct.** The deciding detail is who supplies the logic. In symbolic AI, experts encode their knowledge as explicit rules that the system applies. Classical machine learning and deep learning both learn their logic from data during training, and generative AI creates new content from patterns learned in pre-training.

**How to reason it out**

1. Ask where the tool's decision logic comes from.
2. Logic written by experts as rules points to symbolic AI.
3. Logic learned from data points to machine learning or deep learning.
4. Creating new content points to generative AI.

> **Exam tip:** Hand-written rules and symbols = symbolic AI; learned from data = machine learning.

</details>

📖 Learn this topic: [CT-GenAI: Generative AI and LLM Fundamentals for Software Testing](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/istqb-ct-genai-generative-ai-llm-fundamentals/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)

---

## Question 2

*Introduction to Generative AI for Software Testing*

**Which statement BEST describes classical machine learning, as distinct from deep learning?** Choose one.

- **a.** It encodes expert knowledge as symbols and logical rules that the system applies to new cases
- **b.** It relies on data preparation and on features that people select before the model is trained
- **c.** It reuses a model pre-trained on broad data so test tasks need no additional training phase
- **d.** It uses neural networks that learn the relevant features directly from large raw datasets

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Encoding knowledge as symbols and rules is symbolic AI; classical machine learning learns from data instead.
- **b** ✅ Classical machine learning is data-driven but depends on data preparation and manual feature selection before training.
- **c** ❌ Applying a pre-trained model without a further training phase is the key advantage of generative AI, not classical machine learning.
- **d** ❌ Learning features automatically with neural networks is what defines deep learning, not classical machine learning.

**The concept.** Classical machine learning is a data-driven approach that needs data preparation, feature selection and model training.

**Why this is correct.** Both classical machine learning and deep learning learn from data, so the difference is feature handling. In classical machine learning, people prepare the data and select the features the model trains on. Deep learning's neural networks learn features automatically. Rules written by experts are symbolic AI, and using a pre-trained model directly is the generative AI advantage.

**How to reason it out**

1. Note that both approaches learn from data.
2. Ask who decides the features: people or the model.
3. People selecting features means classical machine learning.
4. Eliminate the descriptions of symbolic AI and generative AI.

> **Exam tip:** Classical ML: humans prepare data and pick features; deep learning finds the features itself.

</details>

📖 Learn this topic: [CT-GenAI: Generative AI and LLM Fundamentals for Software Testing](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/istqb-ct-genai-generative-ai-llm-fundamentals/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)

---

## Question 3

*Introduction to Generative AI for Software Testing*

**A tester pastes a user story and its acceptance criteria into an LLM the day before a refinement meeting. Which use of the LLM BEST supports requirements analysis at this point?** Choose one.

- **a.** List the ambiguous, inconsistent or missing details and the questions to raise about them
- **b.** Draft the test completion report for the sprint in which the story will be delivered
- **c.** Produce executable test scripts for each acceptance criterion in the team's test framework
- **d.** Classify the anomalies found in earlier sprints by their severity and their priority

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Requirements analysis is about the test basis itself: the LLM flags ambiguities, inconsistencies and gaps and drafts clarifying questions for the stakeholders in the meeting.
- **b** ❌ A test completion report is testware created at the end of testing. It does nothing to clarify the story before refinement.
- **c** ❌ Generating scripts is test automation support. It also builds on the story as written instead of improving it before the meeting.
- **d** ❌ Classifying anomalies is test result analysis. It works on past results, not on the story under refinement.

**The concept.** LLMs can analyse requirements and other test basis to find ambiguities, inconsistencies and missing information, and generate questions for stakeholders.

**Why this is correct.** Before refinement, the useful contribution is improving the story: the syllabus lists identifying ambiguities, inconsistencies or missing information, and generating meaningful clarification questions, as the requirements analysis capability. Scripts, anomaly classification and reports are real LLM capabilities, but they belong to later activities and none of them improves the story.

**How to reason it out**

1. Note the timing: the story is being refined, so the test basis is the target.
2. Recall the requirements analysis capability: find ambiguities, inconsistencies and gaps, and draft clarifying questions.
3. Recognise the other options as automation support, result analysis and testware creation.

> **Exam tip:** Requirements analysis with an LLM = find what is unclear or missing, then ask the stakeholders.

</details>

📖 Learn this topic: [CT-GenAI: LLM Capabilities for Test Tasks, AI Chatbots and LLM-Powered Testing Applications](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/ct-genai-llm-capabilities-for-test-tasks-and-chatbots/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)

---

## Question 4

*Introduction to Generative AI for Software Testing*

**A test team plans to train a deep learning model on thousands of screenshots so that it can classify GUI rendering failures. Which expectation about this project is MOST accurate?** Choose one.

- **a.** The model learns visual features itself, but people will still label screenshots and validate results
- **b.** Engineers need to express each type of rendering failure as a logical rule before the model can learn it
- **c.** Engineers first need to define visual features such as edge counts and colour ratios for the model to use
- **d.** The model can classify the screenshots at once, because deep learning models need no training phase

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Deep learning learns features from data without manual feature definition, yet in practice still needs human work such as data annotation, tuning and result validation.
- **b** ❌ Expressing knowledge as logical rules is symbolic AI. A deep learning model learns the patterns from the labelled examples.
- **c** ❌ Manual feature definition is typical of classical machine learning. Deep learning finds features in images on its own.
- **d** ❌ The team is training its own model, so a training phase is unavoidable. Skipping training is the advantage of applying a pre-trained generative model.

**The concept.** Deep learning uses neural networks to learn features automatically from large, complex data such as images, but often still needs human involvement.

**Why this is correct.** Two facts combine here. First, deep learning does not need people to define features: the neural network learns them from the screenshots. Second, that does not remove people from the project, because training data must be annotated and results validated. The tempting options either bring back manual feature design (classical machine learning), drop training altogether (which applies only to using an already pre-trained generative model), or require rules (symbolic AI).

**How to reason it out**

1. Identify the approach: the team trains its own deep learning model.
2. Recall that deep learning learns features automatically.
3. Recall that human annotation, tuning and validation are still needed in practice.
4. Reject options that describe classical ML, symbolic AI or using a pre-trained model.

> **Exam tip:** Deep learning automates feature finding, not the whole project: labelling and validation remain human work.

</details>

📖 Learn this topic: [CT-GenAI: Generative AI and LLM Fundamentals for Software Testing](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/istqb-ct-genai-generative-ai-llm-fundamentals/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)

---

## Question 5

*Prompt Engineering for Effective Software Testing*

**A tester begins a prompt with: "Act as a senior test manager reviewing a draft test plan." Which prompt component does this sentence MAINLY provide?** Choose one.

- **a.** Role
- **b.** Constraints
- **c.** Context
- **d.** Instruction

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ The sentence sets the persona and perspective the model should adopt, which is the role component. It shapes the responsibilities and tone the LLM takes on.
- **b** ❌ Constraints restrict how the task is carried out on the input data. Nothing in the sentence limits or restricts the response.
- **c** ❌ Context is background about the test object and the functionality under test. The sentence describes who the model should be, not the system being tested.
- **d** ❌ Although it starts with a verb, the sentence does not state the task to perform. The task (for example, list the plan's gaps) would be the instruction.

**The concept.** The role component tells the LLM which perspective or persona to adopt, such as tester, test manager or test automation engineer.

**Why this is correct.** In the six-component prompt structure, the role defines the persona the model takes when it responds, which helps it pick suitable responsibilities and tone. "Act as a senior test manager" is a classic role statement. The rest of the sentence only tells the persona what it is doing in general; the specific task, the plan itself and any restrictions would be separate instruction, input data and constraint components.

**How to reason it out**

1. Ask what the sentence tells the model: who to be, what to know, what to do, or what not to do.
2. "Act as …" defines a persona, which is the role.
3. Check that no task, background on the test object, or restriction is actually stated.

> **Exam tip:** "Act as / You are a …" = role: the perspective the LLM takes.

</details>

📖 Learn this topic: [CT-GenAI: Prompt Structure, Prompting Techniques and System vs User Prompts](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/istqb-ct-genai-prompt-structure-techniques-system-prompts/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)

---

## Question 6

*Prompt Engineering for Effective Software Testing*

**A test design prompt includes the line: "Do not use real customer names in test data, and cover the checkout flow alone." Which prompt component is this line?** Choose one.

- **a.** Output format
- **b.** Constraints
- **c.** Context
- **d.** Instruction

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Output format shapes the structure of the response, such as a table or Gherkin. The line says nothing about how the answer is laid out.
- **b** ✅ The line restricts how the task is carried out: what data may not be used and what scope is allowed. Restrictions and special considerations are the constraints component.
- **c** ❌ Context gives background about the test object. The line gives no background; it sets limits the response must respect.
- **d** ❌ The instruction states the task itself, such as "design test cases for checkout". This line limits that task rather than defining it.

**The concept.** Constraints outline restrictions or special considerations the LLM must respect, and they specify how the instruction is applied to the input data.

**Why this is correct.** The line forbids a kind of test data and narrows the scope to one flow. Both are restrictions on how the task is performed, which the syllabus calls constraints. It is not the instruction, because it does not name the task; it is not context, because it gives no background on the system; and it is not output format, because it does not describe the response's structure.

**How to reason it out**

1. Identify what the line does: it limits what the model may produce.
2. Restrictions and special considerations map to the constraints component.
3. Rule out instruction (the task), context (background) and output format (structure).

> **Exam tip:** Limits on scope, data or behaviour = constraints.

</details>

📖 Learn this topic: [CT-GenAI: Prompt Structure, Prompting Techniques and System vs User Prompts](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/istqb-ct-genai-prompt-structure-techniques-system-prompts/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)

---

## Question 7

*Prompt Engineering for Effective Software Testing*

**A tester gives an LLM a set of user stories and asks it to flag statements that contradict each other or leave the expected behaviour undefined. Which test analysis task is GenAI MAINLY supporting here?** Choose one.

- **a.** Performing coverage analysis of the test basis
- **b.** Generating test conditions from the test basis
- **c.** Identifying potential defects in the test basis
- **d.** Prioritizing test conditions by risk level

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Coverage analysis maps requirements to existing test conditions to find gaps in testing. Here no test conditions are involved yet.
- **b** ❌ Generating test conditions breaks requirements into testable statements. The tester is not asking for test conditions but for problems in the stories themselves.
- **c** ✅ Contradictions, ambiguities and missing behaviour in user stories are defects in the test basis. Flagging them before test design is one of the test analysis tasks GenAI can support.
- **d** ❌ Risk-based prioritization ranks test conditions by likelihood and impact of failure. The request is about inconsistent or incomplete stories, not priorities.

**The concept.** GenAI can analyse the test basis for inconsistencies, ambiguities and incomplete information that could lead to defects.

**Why this is correct.** Contradictory statements and undefined behaviour are classic defects in the test basis. Asking an LLM to flag them is the test analysis task "identify potential defects in the test basis". The other options are real test analysis tasks too, but each produces something different: test conditions, a coverage mapping or a priority ranking.

**How to reason it out**

1. Look at what the LLM is asked to produce: a list of problems in the stories.
2. Problems in requirements or user stories are defects in the test basis.
3. Rule out tasks that produce test conditions, coverage maps or priorities.

> **Exam tip:** Ambiguous, inconsistent or incomplete requirements flagged by an LLM = defects in the test basis.

</details>

📖 Learn this topic: [CT-GenAI: Applying Prompt Engineering to Test Analysis, Design, Regression and Monitoring](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/istqb-ct-genai-prompt-engineering-for-test-tasks/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)

---

## Question 8

*Prompt Engineering for Effective Software Testing*

**Which description BEST matches the execution success rate metric used to evaluate GenAI results on a test task?** Choose one.

- **a.** The share of effort saved compared with writing the same test scripts by hand
- **b.** The share of generated test cases that correctly identify real anomalies
- **c.** The share of generated test scripts that run as is in the test environment
- **d.** The share of specified requirements that the generated test cases cover

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Effort saved against manual work is time efficiency. A script can save time and still fail to run.
- **b** ❌ Correctly identifying anomalies is the syllabus example for precision, which judges correctness against one specific objective.
- **c** ✅ Execution success rate measures the proportion of generated test artefacts that execute successfully as is, for example without syntax errors or output format issues.
- **d** ❌ Covering the specified requirements is the syllabus example for accuracy, which measures overall correctness against requirements or expert-written tests.

**The concept.** Execution success rate is the proportion of generated test artefacts that can be executed successfully as is in the test environment.

**Why this is correct.** The syllabus defines execution success rate as the proportion of generated test artefacts that run as is in the test environment, and its example is counting how many generated scripts execute without syntax errors or output format issues. The other descriptions are the syllabus examples for accuracy (requirements covered), precision (anomalies correctly identified) and time efficiency (time saved versus manual work).

**How to reason it out**

1. Look for the description that concerns running the artefacts.
2. Recall that execution success rate is about artefacts working as is in the test environment.
3. Map the other descriptions to accuracy, precision and time efficiency.

> **Exam tip:** Execution success rate = how many generated artefacts run as is, with no fixing.

</details>

📖 Learn this topic: [CT-GenAI: Evaluating GenAI Test Results and Refining Prompts](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/istqb-ct-genai-evaluate-genai-results-refine-prompts/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)

---

## Question 9

*Prompt Engineering for Effective Software Testing*

**A tester is checking a structured prompt for a test design task. Which line of the prompt is the output format component?** Choose one.

- **a.** "Act as a test analyst who specialises in testing e-commerce checkout journeys."
- **b.** "Present each test case as a table row with ID, steps and expected result."
- **c.** "Limit the test cases to the payment step and leave out the refund journey."
- **d.** "Derive test cases from each acceptance criterion in the user story below."

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ This line sets the persona the model should adopt, which is the role component.
- **b** ✅ This line specifies the structure of the response (a table with named columns), which is exactly what the output format component does.
- **c** ❌ This line restricts the scope of the task. It is a constraint, not a description of how the response is laid out.
- **d** ❌ This line tells the model what task to perform on the input, so it is the instruction.

**The concept.** The output format component denotes the expected format, structure or characteristics of the response.

**Why this is correct.** Each option is one of the six components. Only the table line describes how the answer must be structured, so it is the output format. The scope limit is a constraint, the derive-from-criteria line is the instruction, and the specialist persona is the role. Testers often confuse output format with constraints because both shape the response; the difference is that output format concerns layout and structure, while constraints concern what is allowed.

**How to reason it out**

1. Classify each line by its job: persona, task, restriction or response structure.
2. Pick the line that describes the shape of the answer (table, columns).
3. Separate it from the scope restriction, which is a constraint.

> **Exam tip:** How the answer looks (table, JSON, Gherkin, columns) = output format.

</details>

📖 Learn this topic: [CT-GenAI: Prompt Structure, Prompting Techniques and System vs User Prompts](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/istqb-ct-genai-prompt-structure-techniques-system-prompts/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)

---

## Question 10

*Managing Risks of Generative AI in Software Testing*

**Which description BEST matches a hallucination in LLM output produced for a software test task?** Choose one.

- **a.** Output that systematically favours certain assumptions inherited from training data
- **b.** Output that appears factually incorrect or irrelevant to the given task
- **c.** Output that misapplies cause-and-effect or conditional logic to reach a conclusion
- **d.** Output that differs between two runs of the same prompt with identical input data

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ A systematic tilt that comes from the training data is a bias. A hallucination is incorrect or irrelevant content, not a consistent preference.
- **b** ✅ This is the syllabus definition of a hallucination: content that looks plausible but is wrong or does not belong to the task, such as a test case for a feature that does not exist.
- **c** ❌ Misinterpreting logical structures such as conditions or cause and effect is a reasoning error, not a hallucination.
- **d** ❌ Variation between runs is the non-deterministic behaviour of LLMs. It is not itself a defect in the content of any one response.

**The concept.** A hallucination is LLM output that appears factually incorrect or irrelevant to the task it was given.

**Why this is correct.** The syllabus defines hallucinations as output that appears factually incorrect or irrelevant to a given task. In testing they show up as fictitious or irrelevant test cases, incorrect or non-functioning test scripts, or tests that verify acceptance criteria that do not exist. The other descriptions name the two sibling defect types (reasoning errors and biases) and the separate property of non-deterministic output.

**How to reason it out**

1. Separate the three defect types: hallucination, reasoning error, bias.
2. Hallucination = incorrect or irrelevant content.
3. Faulty logic = reasoning error; skew from training data = bias; run-to-run variation = non-determinism.

> **Exam tip:** Invented or irrelevant content = hallucination.

</details>

📖 Learn this topic: [CT-GenAI: Hallucinations, Reasoning Errors and Bias in LLM Testing](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/istqb-ct-genai-hallucinations-reasoning-errors-bias/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)

---

## Question 11

*Managing Risks of Generative AI in Software Testing*

**According to the CT-GenAI syllabus, what is the MAIN reason LLMs make reasoning errors on tasks such as test case prioritization?** Choose one.

- **a.** They rely on pattern matching rather than on true logical reasoning
- **b.** Their context window is too small to hold a complete set of test cases
- **c.** Their temperature setting adds randomness to the tokens they generate
- **d.** Their training data favours English-language sources over other sources

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ The syllabus states that, unlike humans, LLMs lack true logical reasoning and rely on pattern matching, which leads to faulty logic in tasks such as prioritization and mathematical reasoning.
- **b** ❌ A limited context window restricts how much text the model can consider, but the syllabus attributes reasoning errors to pattern matching, not window size.
- **c** ❌ Temperature controls variability between outputs. Lowering it gives more consistent output, but it does not give the model logical reasoning.
- **d** ❌ A skew in training data explains bias, such as underrepresented non-English perspectives. It does not explain faulty logic.

**The concept.** Reasoning errors occur when LLMs misinterpret logical structures; the root cause is that LLMs rely on pattern matching rather than true logical reasoning.

**Why this is correct.** Reasoning errors are misinterpretations of cause-and-effect, conditional logic or step-by-step processes. The syllabus explains that LLMs, unlike humans, lack true logical reasoning and rely on pattern matching, so tasks that require logic, such as test planning and test case prioritization, are exposed. Training-data skew explains bias, and temperature and context window are separate properties that do not create or remove the lack of reasoning.

**How to reason it out**

1. Identify the defect type named in the question: reasoning error.
2. Recall the syllabus cause: pattern matching instead of true logical reasoning.
3. Reject causes that belong to bias (training data) or to output variability (temperature).

> **Exam tip:** LLMs pattern-match; they do not truly reason, so logic-heavy test tasks need checking.

</details>

📖 Learn this topic: [CT-GenAI: Hallucinations, Reasoning Errors and Bias in LLM Testing](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/istqb-ct-genai-hallucinations-reasoning-errors-bias/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)

---

## Question 12

*Managing Risks of Generative AI in Software Testing*

**A tester asks an LLM to generate sample customer records for a test. One generated record contains a real customer's account number that was never part of the prompt. Which data privacy concern does this illustrate BEST?** Choose one.

- **a.** Lack of control over how the tool stores submitted data
- **b.** Compliance risk from processing data without a legal basis
- **c.** Data poisoning carried out against the model's training set
- **d.** Unintentional data exposure through the generated output

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ This concern is about the tool keeping or processing submitted data without consent or control. Here the problem is what the output revealed, not how the input was stored.
- **b** ❌ Compliance risk arises when the organization processes data without meeting regulations such as GDPR. The scenario describes the model leaking data in its output.
- **c** ❌ Data poisoning is an attack that manipulates training data. Nothing in the scenario points to an attacker altering what the model learned.
- **d** ✅ The model produced output that revealed sensitive information nobody supplied in the prompt, which is the syllabus description of unintentional data exposure.

**The concept.** Unintentional data exposure: GenAI models may generate outputs that accidentally reveal sensitive information.

**Why this is correct.** The syllabus lists three data privacy concerns: unintentional data exposure, lack of control over data usage and compliance risks. A real account number appearing in output it was never given is the model revealing sensitive information by accident, so it is unintentional data exposure. Lack of control concerns what the tool does with data you send it, compliance risk concerns the organization's legal obligations, and data poisoning is an attack vector, not a privacy concern.

**How to reason it out**

1. Note where the sensitive data appeared: in the model's output.
2. Note that the tester never supplied it.
3. Output that accidentally reveals sensitive information is unintentional data exposure.

> **Exam tip:** Sensitive data leaking out of a GenAI answer = unintentional data exposure.

</details>

📖 Learn this topic: [CT-GenAI: Data Privacy and Security Risks of GenAI in Testing](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/istqb-ct-genai-data-privacy-security-risks/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)

---

## Question 13

*Managing Risks of Generative AI in Software Testing*

**A test team uses a powerful GenAI model for several tasks. Which task would typically consume the MOST energy per request?** Choose one.

- **a.** Generating a plainer rewording of an existing test case description
- **b.** Generating a one-line title that summarizes a long defect report
- **c.** Generating a list of boundary values for each numeric input field on a form
- **d.** Generating example screen images to illustrate a visual test report

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Rewording text is a text-generation task, which the syllabus places far below image generation in energy use.
- **b** ❌ Summarizing into a short text is text generation; its energy per request is small compared with image generation.
- **c** ❌ This is short text generation, which uses only a small fraction of the energy of generating an image.
- **d** ✅ Image generation is the syllabus example of a heavy task: one image from a powerful model can use about as much energy as fully charging a smartphone.

**The concept.** The complexity of a task and the computational resources it needs determine how much energy a GenAI request consumes.

**Why this is correct.** The syllabus contrasts two outputs: generating a single image with a powerful model can consume about as much energy as fully charging a smartphone, while generating text consumes only a small percentage of a smartphone's charge. Every option except the image task is a text-generation task, however useful, so the image task is the most energy-intensive per request.

**How to reason it out**

1. Identify the type of output each task produces.
2. Recall that image generation is far more compute-intensive than text generation.
3. Pick the task that produces images.

> **Exam tip:** Image generation costs far more energy per request than text generation.

</details>

📖 Learn this topic: [CT-GenAI: Energy Use of GenAI and AI Regulations, Standards and Frameworks](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/istqb-ct-genai-energy-consumption-ai-regulations-standards/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)

---

## Question 14

*Managing Risks of Generative AI in Software Testing*

**Where do LLM biases MAINLY originate, according to the CT-GenAI syllabus?** Choose one.

- **a.** In the random seed set for the sampling process
- **b.** In the data on which the model was trained
- **c.** In the temperature value used during inference
- **d.** In the tokenizer that splits text into subwords

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ A seed makes the pseudo-random sequence repeatable. It improves reproducibility and has nothing to do with systematic bias.
- **b** ✅ The syllabus states that LLM biases originate from the data on which the model was trained, leading to output that favours certain information, approaches or assumptions.
- **c** ❌ Temperature controls how random the sampling is. It affects variability, not which assumptions the model systematically favours.
- **d** ❌ Tokenization turns text into tokens for processing. The syllabus does not name it as the source of bias.

**The concept.** LLM bias comes from the training data and makes output favour certain information, approaches or assumptions.

**Why this is correct.** The syllabus traces bias to the training data: a model trained mostly on English-language data, for example, may underrepresent non-English perspectives. In testing this shows up when generating test data or refining acceptance criteria. Temperature, seed and tokenization are inference mechanics; they influence how output is produced but are not where systematic preferences come from.

**How to reason it out**

1. Recall the definition of bias in 3.1.1.
2. The origin named is the training data.
3. Inference settings such as temperature and seed affect variability, not bias.

> **Exam tip:** Bias in = bias out: it starts in the training data.

</details>

📖 Learn this topic: [CT-GenAI: Hallucinations, Reasoning Errors and Bias in LLM Testing](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/istqb-ct-genai-hallucinations-reasoning-errors-bias/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)

---

## Question 15

*LLM-Powered Test Infrastructure for Software Testing*

**Which statement BEST describes an LLM-powered test infrastructure, as opposed to a traditional AI chatbot?** Choose one.

- **a.** A system that integrates an LLM into the test process to support automation, reasoning and decisions
- **b.** A system that answers test questions from scripted responses chosen by predefined matching rules
- **c.** A system that sends the tester's typed prompt unchanged to an LLM and then shows its raw response
- **d.** A system that lets testers hold open-ended conversations with an LLM to clarify test concepts

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ This is how the syllabus defines LLM-powered test infrastructure: the LLM is built into the test process to enhance automation, reasoning and decision-making on test tasks such as analysing requirements and generating test cases.
- **b** ❌ Scripted, rule-based responses describe a rule-based chatbot. An LLM-powered infrastructure generates insights dynamically from context.
- **c** ❌ The typical architecture has a back end that prepares prompts and post-processes the raw output; passing prompts and responses through untouched leaves out the components that make it test infrastructure.
- **d** ❌ Conversational interaction is the primary focus of a traditional AI chatbot, which is exactly what the test infrastructure is contrasted with.

**The concept.** An LLM-powered test infrastructure integrates an LLM into the test process to enhance automation, reasoning and decision-making, rather than focusing on conversation.

**Why this is correct.** The syllabus contrasts LLM-powered test infrastructure with a traditional AI chatbot: the chatbot primarily focuses on conversational interaction, while the test infrastructure is designed to support testing by processing test-related queries, analysing requirements, generating test cases and evaluating outputs. Scripted rule-based answers and an unprocessed pass-through to the LLM both miss what the architecture adds.

**How to reason it out**

1. Identify what the system is built for: conversation, or work inside the test process.
2. Test infrastructure processes test queries, analyses requirements, generates and evaluates test artefacts.
3. Reject descriptions of chatbots, rule-based bots or a bare pass-through to the model.

> **Exam tip:** Chatbot = conversation; LLM-powered test infrastructure = LLM built into the test process.

</details>

📖 Learn this topic: [CT-GenAI: LLM-Powered Test Infrastructure, RAG and LLM Agents](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/istqb-ct-genai-rag-llm-agents-test-infrastructure/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)

---

## Question 16

*LLM-Powered Test Infrastructure for Software Testing*

**In the typical architecture of an LLM-powered test infrastructure, which component handles authentication, data retrieval and prompt preparation?** Choose one.

- **a.** The vector database, which stores embeddings of document chunks for similarity search
- **b.** The LLM, which interprets testware and generates responses from structured prompts
- **c.** The back end, which processes user input and manages the interaction with the LLM
- **d.** The front end, which is the interface where testers enter their queries and commands

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ A vector database is one of the data sources the back end integrates. It serves semantic retrieval but does not authenticate users or build prompts.
- **b** ❌ The LLM generates responses from the structured prompts it receives; the prompts are prepared for it by the back end.
- **c** ✅ The syllabus assigns authentication, data retrieval, prompt preparation and interaction with the LLM to the back end.
- **d** ❌ The front end is the user interface for entering queries or commands; it does not prepare prompts or authenticate against data sources.

**The concept.** The architecture has a front end (user interface), a back end (authentication, data retrieval, prompt preparation, LLM interaction, post-processing), external data sources and the LLM.

**Why this is correct.** The back end processes user input and manages the critical functions: authentication, data retrieval, prompt preparation and interaction with the LLM. The front end only collects queries and shows results, the vector database is a data source the back end draws on, and the LLM generates responses from the prompts the back end prepares.

**How to reason it out**

1. List the four parts: front end, back end, data sources, LLM.
2. Match each function to the part that owns it.
3. Authentication, retrieval and prompt preparation all sit in the back end.

> **Exam tip:** Front end = interface; back end = authentication, retrieval, prompt preparation, LLM calls.

</details>

📖 Learn this topic: [CT-GenAI: LLM-Powered Test Infrastructure, RAG and LLM Agents](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/istqb-ct-genai-rag-llm-agents-test-infrastructure/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)

---

## Question 17

*LLM-Powered Test Infrastructure for Software Testing*

**Which statement BEST describes fine-tuning a language model for a specific test task?** Choose one.

- **a.** Retrieving relevant project documents at query time and adding them to each prompt as extra context
- **b.** Training a new model from scratch on the organization's own test artefacts and requirement documents
- **c.** Giving the model a few worked examples inside the prompt to guide the format of its response
- **d.** Further training a pre-trained model on a labeled, task-specific dataset to update its weights

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ This describes retrieval-augmented generation. RAG supplies context with each prompt and leaves the model's weights unchanged.
- **b** ❌ Fine-tuning starts from a pre-trained model and adapts it; it does not build a new model from nothing.
- **c** ❌ This is few-shot prompting. The examples influence one response but do not train the model.
- **d** ✅ This matches the syllabus: fine-tuning adapts a pre-trained LLM or SLM by further training it on a targeted dataset, and the glossary describes it as a supervised process that updates the model's weights.

**The concept.** Fine-tuning further trains a pre-trained LLM or SLM on a targeted dataset so that it adapts to a task or domain.

**Why this is correct.** The syllabus defines fine-tuning as adapting a pre-trained language model (an LLM or SLM) to specific tasks or domains by further training it on a targeted dataset; the glossary adds that it is a supervised process using labeled examples to update the model's weights. RAG and few-shot prompting change what goes into the prompt, not the model, and training from scratch skips the pre-trained starting point that fine-tuning relies on.

**How to reason it out**

1. Ask whether the model itself is changed or only its input.
2. Fine-tuning changes the weights by further training on labeled examples.
3. Check that the starting point is an existing pre-trained model.

> **Exam tip:** Fine-tuning = more training of a pre-trained model on targeted data; prompts and RAG leave the weights alone.

</details>

📖 Learn this topic: [CT-GenAI: Fine-Tuning LLMs and SLMs and LLMOps for Testing](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/istqb-ct-genai-fine-tuning-llmops-test-tasks/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)

---

## Question 18

*Deploying and Integrating Generative AI in Test Organizations*

**Which statement BEST defines shadow AI in a test organization?** Choose one.

- **a.** GenAI output placed into testware with no marking to show it was generated by a model
- **b.** GenAI models that were trained on data the organization has not yet reviewed or classified
- **c.** GenAI features running unnoticed inside test tools the organization has already approved
- **d.** GenAI tools or systems used in the organization without formal approval or oversight

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Unmarked output breaks a transparency obligation of the GenAI process guidelines; it is not what shadow AI means.
- **b** ❌ Unreviewed training data is a data-quality or governance concern, not the definition of shadow AI.
- **c** ❌ Features inside an approved tool fall under that tool's approval. Shadow AI is about tools nobody approved or oversees.
- **d** ✅ This is the syllabus glossary definition: the defining feature is the lack of formal approval or oversight, not where the tool runs or what it produces.

**The concept.** Shadow AI is the use of GenAI tools or systems within an organization without formal approval or oversight.

**Why this is correct.** The syllabus defines shadow AI by its governance gap: the tool is used without formal approval or oversight. Unmarked generated content and unreviewed training data are real issues, but they are covered by transparency rules and data quality, and a feature inside an approved tool is not unapproved.

**How to reason it out**

1. Look for the governance gap in each option.
2. Shadow AI means no formal approval and no oversight.
3. Reject options about transparency or data quality, which are separate concerns.

> **Exam tip:** Shadow AI = GenAI used without formal approval or oversight.

</details>

📖 Learn this topic: [CT-GenAI: GenAI Adoption Roadmap, Shadow AI and LLM Selection](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/istqb-ct-genai-adoption-roadmap-shadow-ai-llm-selection/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)

---

## Question 19

*Deploying and Integrating Generative AI in Test Organizations*

**Which TWO risks does the CT-GenAI syllabus associate with shadow AI? (Select TWO.)** Choose 2.

- **a.** Lower test coverage caused by prompts that testers have not reviewed with their peers
- **b.** Non-compliance with industry standards and regulations, with legal consequences
- **c.** Model drift caused by testers fine-tuning shared models without close monitoring
- **d.** Disputes over intellectual property caused by tools with unclear licensing terms
- **e.** Higher energy consumption caused by testers choosing models that are oversized

<details>
<summary>Show answer and explanation</summary>

**Answer: b, d**

- **a** ❌ Prompt quality affects output quality, but it is not one of the shadow AI risks the syllabus names.
- **b** ✅ The syllabus names compliance and regulatory issues: unapproved tools can lead to non-compliance and legal consequences.
- **c** ❌ Model drift and fine-tuning belong to LLMOps topics; the syllabus does not list them as shadow AI risks.
- **d** ✅ The syllabus names vague intellectual property as a shadow AI risk: unclear licensing can expose users to IP disputes.
- **e** ❌ Energy use is a GenAI concern covered with environmental considerations, not one of the shadow AI risks listed.

**The concept.** Shadow AI risks: information security and data privacy weaknesses, compliance and regulatory issues, and vague intellectual property.

**Why this is correct.** The syllabus lists three risk areas for shadow AI: security and data privacy (personal tools may lack robust security), compliance and regulatory issues (unapproved tools can break standards and regulations), and vague intellectual property (unclear licensing can lead to IP disputes). Energy, drift and coverage are GenAI topics elsewhere, not shadow AI risks.

**How to reason it out**

1. Recall the three shadow AI risk areas: security/privacy, compliance, intellectual property.
2. Match each option to one of them.
3. Reject risks that belong to other GenAI topics.

> **Exam tip:** Shadow AI risks: security and privacy, compliance, intellectual property.

</details>

📖 Learn this topic: [CT-GenAI: GenAI Adoption Roadmap, Shadow AI and LLM Selection](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/istqb-ct-genai-adoption-roadmap-shadow-ai-llm-selection/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)

---

## Question 20

*Deploying and Integrating Generative AI in Test Organizations*

**A test organization trained every tester in prompt engineering and gave all teams LLM access. Six months later, test processes, role descriptions and review duties are unchanged, and GenAI use has stalled. What did the change approach MOST likely neglect?** Choose one.

- **a.** The model choice, since a more capable LLM would have driven more test usage
- **b.** The budget side, since testers avoid tools whose recurring cost is unknown
- **c.** The organizational aspects of the change, alongside its technical skill-building
- **d.** The technical aspects of the change, such as deeper prompt engineering skills

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Nothing in the scenario points to model capability as the problem; a better model does not change unchanged roles, processes and review duties.
- **b** ❌ Recurring cost matters when selecting models (section 5.1), but the scenario describes unchanged roles and processes, not a cost concern.
- **c** ✅ The syllabus says the transformation involves both technical skills and organizational aspects, including evolving traditional testing roles. Training and access covered only the technical side, which matches the symptom: nothing about how people work changed.
- **d** ❌ Prompt engineering training was already delivered to every tester, so the technical aspects are the part that was addressed.

**The concept.** Change management for GenAI adoption combines building GenAI skills with evolving testing roles and processes: technical skills and organizational aspects together.

**Why this is correct.** The syllabus frames successful GenAI implementation as a structured change-management effort with two parts: building essential GenAI skills and evolving traditional testing roles to embrace AI-enabled test processes. Here the skills part was done (training, access), but roles, processes and review responsibilities stayed as before, so GenAI had no defined place in daily work. A better model or a cost estimate does not fix that gap, and the technical side is the part already covered.

**How to reason it out**

1. Note what was done: training and tool access (technical skills).
2. Note what was left unchanged: processes, roles and review duties.
3. Recall that the syllabus says the transformation involves both technical skills and organizational aspects.
4. Pick the option naming the neglected organizational aspects.

> **Exam tip:** GenAI adoption is change management: skills AND evolved roles and processes, not tool access alone.

</details>

📖 Learn this topic: [CT-GenAI: Managing Change, Building GenAI Skills and Evolving Test Roles](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/istqb-ct-genai-change-management-skills-test-roles/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)

---

[← Back to the CT-GenAI study guide](README.md)
