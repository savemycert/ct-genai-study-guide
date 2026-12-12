# CT-GenAI Study Guide: ISTQB Certified Tester Testing with Generative AI (CT-GenAI)

A free, open study guide for the **ISTQB Certified Tester Testing with Generative AI (CT-GenAI)** exam. It covers every domain and topic in the official exam guide as a checklist, lists the facts worth memorizing, and links each topic to a full free lesson.

Maintained by [SaveMyCert](https://www.savemycert.com/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide), where you can read every lesson free, [practice with explained questions](https://www.savemycert.com/practice/istqb-testing-with-generative-ai/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide) and [take timed mock exams](https://www.savemycert.com/mocks/istqb-testing-with-generative-ai/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide).

## Contents

- [Exam at a glance](#exam-at-a-glance)
- [Exam domains](#exam-domains)
- [Syllabus checklist](#syllabus-checklist)
  - [Domain 1: Introduction to Generative AI for Software Testing](#domain-1-introduction-to-generative-ai-for-software-testing)
  - [Domain 2: Prompt Engineering for Effective Software Testing](#domain-2-prompt-engineering-for-effective-software-testing)
  - [Domain 3: Managing Risks of Generative AI in Software Testing](#domain-3-managing-risks-of-generative-ai-in-software-testing)
  - [Domain 4: LLM-Powered Test Infrastructure for Software Testing](#domain-4-llm-powered-test-infrastructure-for-software-testing)
  - [Domain 5: Deploying and Integrating Generative AI in Test Organizations](#domain-5-deploying-and-integrating-generative-ai-in-test-organizations)
- [How to study for CT-GenAI](#how-to-study-for-ct-genai)
- [Sample questions](sample-questions.md)
- [Free resources](#free-resources)

## Exam at a glance

| | |
|---|---|
| Exam code | CT-GenAI |
| Level | Specialty |
| Questions | 40 |
| Time limit | 60 min |
| Passing score | 30 / 46 (65%) |
| Format | Multiple choice |
| Exam fee |  |
| Valid for | Lifetime |

Exam details change. Always confirm them in the official [ISTQB Certified Tester Testing with Generative AI (CT-GenAI) — exam structure and syllabus](https://istqb.org/certifications/gen-ai/) from ISTQB.

## Exam domains

| # | Domain | Weight | Topics |
|---|---|---|---|
| 1 | [Introduction to Generative AI for Software Testing](#domain-1-introduction-to-generative-ai-for-software-testing) | 17% | 2 |
| 2 | [Prompt Engineering for Effective Software Testing](#domain-2-prompt-engineering-for-effective-software-testing) | 28% | 3 |
| 3 | [Managing Risks of Generative AI in Software Testing](#domain-3-managing-risks-of-generative-ai-in-software-testing) | 25% | 3 |
| 4 | [LLM-Powered Test Infrastructure for Software Testing](#domain-4-llm-powered-test-infrastructure-for-software-testing) | 13% | 2 |
| 5 | [Deploying and Integrating Generative AI in Test Organizations](#domain-5-deploying-and-integrating-generative-ai-in-test-organizations) | 17% | 2 |

That is 5 domains and 12 topics. Spend your time in proportion to the weights: the heaviest domain decides more of your score than the lightest.

## Syllabus checklist

Tick each topic off once you can explain it without notes. The "Must know" facts are the ones questions turn on. Each lesson link goes to the complete, free lesson.

### Domain 1: Introduction to Generative AI for Software Testing

**Weight: 17%.** Types of AI, how large language models work (tokens, context windows, multimodal input), foundation vs instruction-tuned vs reasoning models, what LLMs can do for test tasks, and chatbots vs LLM-powered test tools. Official share: 7 of 40 exam questions.

- [ ] **Generative AI Foundations and Key Concepts**
  <br>1 syllabus section 1.1. Learning objectives: GenAI-1.1.1 (K1) Recall different types of AI: symbolic AI, classical machine learning, deep learning, and generative AI; GenAI-1.1.2 (K2) Explain the basics of generative AI and large language models; GenAI-1.1.3 (K2) Distinguish between foundation, instruction-tuned and reasoning LLMs; GenAI-1.1.4 (K2) Write and execute a given prompt addressing a test task using a multimodal LLM model.
  - 📖 Lesson: [CT-GenAI: Generative AI and LLM Fundamentals for Software Testing](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/istqb-ct-genai-generative-ai-llm-fundamentals/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)
  - Must know: Symbolic AI applies rules written by people; classical machine learning needs data preparation, feature selection and training; deep learning learns features itself but still needs people for labelling, tuning and validation; generative AI uses deep learning to create new content.
  - Must know: The key advantage of generative AI for testing is that pre-trained models apply directly to test tasks with no additional training phase, but the output still needs review.
- [ ] **Leveraging Generative AI in Software Testing: Core Principles**
  <br>1 syllabus section 1.2. Learning objectives: GenAI-1.2.1 (K2) Give examples of key LLM capabilities for test tasks; GenAI-1.2.2 (K2) Compare interaction models when using GenAI for software testing.
  - 📖 Lesson: [CT-GenAI: LLM Capabilities for Test Tasks, AI Chatbots and LLM-Powered Testing Applications](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/ct-genai-llm-capabilities-for-test-tasks-and-chatbots/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)
  - Must know: LLMs interpret requirements, specifications, screenshots, code, test cases and defect reports and generate testware, so they support the whole test process.
  - Must know: The syllabus lists seven key capabilities as examples, not a closed list: requirements analysis and improvement, test case creation support, test oracle generation, test data generation, test automation support, test result analysis, testware creation.

### Domain 2: Prompt Engineering for Effective Software Testing

**Weight: 28%.** Prompt structure, core prompting techniques (chaining, few-shot, meta prompting), system vs user prompts, applying GenAI to test analysis, design, regression automation and monitoring, and evaluating and refining results. Official share: 11 of 40 exam questions, 16 of 46 points.

- [ ] **Effective Prompt Development**
  <br>1 syllabus section 2.1. Learning objectives: GenAI-2.1.1 (K2) Give examples of the structure of prompts used in generative AI for software testing (role, context, instruction, input data, constraints, output format); GenAI-2.1.2 (K2) Differentiate core prompting techniques for software testing (prompt chaining, few-shot prompting, meta prompting); GenAI-2.1.3 (K2) Distinguish between system prompts and user prompts.
  - 📖 Lesson: [CT-GenAI: Prompt Structure, Prompting Techniques and System vs User Prompts](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/istqb-ct-genai-prompt-structure-techniques-system-prompts/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)
  - Must know: A structured prompt has six components: role, context, instruction, input data, constraints and output format; combine the structure with prompting techniques.
  - Must know: Role sets the perspective (tester, test manager, test automation engineer); context describes the test object, its users and the release.
- [ ] **Applying Prompt Engineering Techniques to Software Test Tasks**
  <br>1 syllabus section 2.2. Learning objectives: GenAI-2.2.1 (K3) Apply generative AI to test analysis tasks; GenAI-2.2.2 (K3) Apply generative AI to test design and test implementation tasks; GenAI-2.2.3 (K3) Apply generative AI to automated regression testing; GenAI-2.2.4 (K3) Apply generative AI to test monitoring and control task; GenAI-2.2.5 (K3) Select and apply appropriate prompting techniques for a given context and test task.
  - 📖 Lesson: [CT-GenAI: Applying Prompt Engineering to Test Analysis, Design, Regression and Monitoring](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/istqb-ct-genai-prompt-engineering-for-test-tasks/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)
  - Must know: High-quality, relevant input is the main lever on GenAI output for test tasks: give the data the task depends on.
  - Must know: Test analysis with GenAI produces test conditions such as acceptance criteria, findings on the test basis, risk-based priorities, coverage mappings and technique suggestions.
- [ ] **Evaluate Generative AI Results and Refine Prompts for Software Test Tasks**
  <br>1 syllabus section 2.3. Learning objectives: GenAI-2.3.1 (K2) Understand the metrics for evaluating the results of generative AI on test tasks; GenAI-2.3.2 (K2) Give examples of techniques for evaluating and iteratively refining prompts.
  - 📖 Lesson: [CT-GenAI: Evaluating GenAI Test Results and Refining Prompts](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/istqb-ct-genai-evaluate-genai-results-refine-prompts/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)
  - Must know: Accuracy is overall correctness against expert-written tests, requirements or other standards; precision is correctness for one objective (of what was flagged, how much is real); recall is finding all relevant instances (such as every valid and invalid partition).
  - Must know: Relevance and contextual fit asks whether output is consistent with the test basis and the domain's requirements; diversity asks whether it covers varied user behaviours and edge cases without repetition.

### Domain 3: Managing Risks of Generative AI in Software Testing

**Weight: 25%.** Hallucinations, reasoning errors and biases and how to catch and mitigate them, non-deterministic output, data privacy and security risks, energy use, and the AI regulations, standards and frameworks that apply. Official share: 10 of 40 exam questions.

- [ ] **Hallucinations, Reasoning Errors and Biases**
  <br>1 syllabus section 3.1. Learning objectives: GenAI-3.1.1 (K1) Recall the definitions of hallucinations, reasoning errors and biases in Generative AI systems; GenAI-3.1.2 (K3) Identify hallucinations, reasoning errors and biases in LLM output; GenAI-3.1.3 (K2) Summarize mitigation techniques for GenAI hallucinations, reasoning errors and biases in software test tasks; GenAI-3.1.4 (K1) Recall mitigation techniques for non-deterministic behavior of LLMs.
  - 📖 Lesson: [CT-GenAI: Hallucinations, Reasoning Errors and Bias in LLM Testing](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/istqb-ct-genai-hallucinations-reasoning-errors-bias/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)
  - Must know: Hallucination: output that appears factually incorrect or irrelevant to the task, such as fictitious test cases, non-functioning scripts or tests for non-existent acceptance criteria
  - Must know: Reasoning error: misreading cause and effect, conditional logic or step-by-step processes, because LLMs pattern-match rather than reason; test planning and prioritization are prone
- [ ] **Data Privacy and Security Risks of Generative AI in Software Testing**
  <br>1 syllabus section 3.2. Learning objectives: GenAI-3.2.1 (K2) Explain key data privacy and security risks associated with using generative AI in software testing; GenAI-3.2.2 (K2) Give examples of data privacy and vulnerabilities in using Generative AI in software testing; GenAI-3.2.3 (K2) Summarize mitigation strategies to protect data privacy and enhance security in Generative AI for software testing.
  - 📖 Lesson: [CT-GenAI: Data Privacy and Security Risks of GenAI in Testing](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/istqb-ct-genai-data-privacy-security-risks/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)
  - Must know: Three privacy concerns: unintentional data exposure (sensitive data in the output), lack of control over data usage (stored or processed without consent or control) and compliance risks (legal disputes from breaking rules such as the GDPR)
  - Must know: Security risks: attacks on LLM-powered test infrastructure (data breaches, unauthorized access), exploitation of LLM vulnerabilities, and malicious input that misleads the model
- [ ] **Energy Consumption, Regulations, Standards and Best Practice Frameworks**
  <br>1 syllabus sections 3.3 and 3.4. Learning objectives: GenAI-3.3.1 (K2) Explain the impact of task characteristics and model usage on the energy consumption of Generative AI in software testing; GenAI-3.4.1 (K1) Recall examples of AI regulations, standards and best practice frameworks relevant to Generative AI in software testing.
  - 📖 Lesson: [CT-GenAI: Energy Use of GenAI and AI Regulations, Standards and Frameworks](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/istqb-ct-genai-energy-consumption-ai-regulations-standards/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)
  - Must know: Training and using LLMs needs many specialized computing resources; web-based use loads devices, networks and data centres.
  - Must know: Task complexity and required computational resources drive the energy of a single task: one image with a powerful model can use about a smartphone charge, text a small percentage of one.

### Domain 4: LLM-Powered Test Infrastructure for Software Testing

**Weight: 13%.** Architecture of LLM-powered test tools, Retrieval-Augmented Generation, LLM-powered agents that automate test processes, fine-tuning for test tasks, and LLMOps. Official share: 5 of 40 exam questions.

- [ ] **Architectural Approaches for LLM-Powered Test Infrastructure**
  <br>1 syllabus section 4.1. Learning objectives: GenAI-4.1.1 (K2) Explain key architectural components and concepts of LLM-powered test infrastructure; GenAI-4.1.2 (K2) Summarize Retrieval-Augmented Generation; GenAI-4.1.3 (K2) Explain the role and application of LLM-powered agents in automating test processes.
  - 📖 Lesson: [CT-GenAI: LLM-Powered Test Infrastructure, RAG and LLM Agents](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/istqb-ct-genai-rag-llm-agents-test-infrastructure/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)
  - Must know: An LLM-powered test infrastructure integrates an LLM into the test process; a chatbot is mainly conversational.
  - Must know: The back end handles authentication, data retrieval, prompt preparation, interaction with the LLM and post-processing; the front end is only the interface.
- [ ] **Fine-Tuning and LLMOps: Operationalizing Generative AI for Software Testing**
  <br>1 syllabus section 4.2. Learning objectives: GenAI-4.2.1 (K2) Explain the fine-tuning of language models for specific test tasks; GenAI-4.2.2 (K2) Explain LLMOps and its role in deploying and managing LLMs for test tasks.
  - 📖 Lesson: [CT-GenAI: Fine-Tuning LLMs and SLMs and LLMOps for Testing](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/istqb-ct-genai-fine-tuning-llmops-test-tasks/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)
  - Must know: Fine-tuning further trains a pre-trained LLM or SLM on a labeled, task-specific dataset and updates its weights; prompting and RAG only change the input of each request.
  - Must know: Fine-tuning suits domain reasoning, field-specific vocabulary and organization-specific output formats, such as test cases generated from user stories in the company template.

### Domain 5: Deploying and Integrating Generative AI in Test Organizations

**Weight: 17%.** Shadow AI, a GenAI strategy for testing, choosing LLMs/SLMs, recurring costs and adoption phases, and the skills, team practices and role changes that adoption brings. Official share: 7 of 40 exam questions.

- [ ] **Roadmap for the Adoption of Generative AI in Software Testing**
  <br>1 syllabus section 5.1. Learning objectives: GenAI-5.1.1 (K1) Recall the risks of shadow AI; GenAI-5.1.2 (K2) Explain the key aspects to consider when defining a Generative AI strategy for software testing; GenAI-5.1.3 (K2) Summarize key criteria for selecting LLMs/SLMs for software test tasks in a given context; GenAI-5.1.4 (K1) Recall key phases in the adoption of Generative AI in a test organization.
  - 📖 Lesson: [CT-GenAI: GenAI Adoption Roadmap, Shadow AI and LLM Selection](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/istqb-ct-genai-adoption-roadmap-shadow-ai-llm-selection/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)
  - Must know: Shadow AI is the use of GenAI tools or systems in an organization without formal approval or oversight.
  - Must know: Shadow AI risks: data breaches from weakly secured personal tools, non-compliance with standards and regulations (legal consequences), and IP disputes from unclear licensing.
- [ ] **Manage Change when Adopting Generative AI for Software Testing**
  <br>1 syllabus section 5.2. Learning objectives: GenAI-5.2.1 (K2) Explain the essential skills and knowledge areas required for testers to work effectively with generative AI in test processes; GenAI-5.2.2 (K1) Recall strategies for cultivating AI skills within test teams to support the adoption of Generative AI in test activities; GenAI-5.2.3 (K1) Recognize how test processes and responsibilities shift within a test organization when adopting Generative AI.
  - 📖 Lesson: [CT-GenAI: Managing Change, Building GenAI Skills and Evolving Test Roles](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/istqb-ct-genai-change-management-skills-test-roles/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)
  - Must know: GenAI adoption needs structured change management with two sides: technical skills and organizational aspects (evolved roles and processes).
  - Must know: The three core skills are prompt engineering, understanding model context windows and developing test review methods.

## How to study for CT-GenAI

1. **Read the lesson for each topic** in the checklist above, starting with the heaviest domain. Every lesson is free on the [CT-GenAI revision notes](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide).
2. **Practice straight after reading.** Answer [CT-GenAI practice questions](https://www.savemycert.com/practice/istqb-testing-with-generative-ai/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide) on the topic you just read. Each option comes with an explanation of why it is right or wrong.
3. **Review what you got wrong**, re-read that lesson section, and tick the topic off only when you get its questions right.
4. **Take a full-length [CT-GenAI mock exam](https://www.savemycert.com/mocks/istqb-testing-with-generative-ai/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)** under the real time limit. Aim to pass mocks comfortably before you book.
5. **On the last day**, skim the [CT-GenAI cheat sheet](https://www.savemycert.com/cheat-sheet/istqb-testing-with-generative-ai/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide) instead of starting anything new.

## Sample questions

[sample-questions.md](sample-questions.md) has 20 worked CT-GenAI questions with the answer, why each option is right or wrong, and the reasoning steps.

## Free resources

- [ISTQB Certified Tester Testing with Generative AI (CT-GenAI) — exam structure and syllabus](https://istqb.org/certifications/gen-ai/): the official source (ISTQB)
- [CT-GenAI certification overview](https://www.savemycert.com/certifications/istqb-testing-with-generative-ai/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide)
- [CT-GenAI revision notes](https://www.savemycert.com/revision/istqb-testing-with-generative-ai/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide): every lesson, free to read
- [CT-GenAI practice questions](https://www.savemycert.com/practice/istqb-testing-with-generative-ai/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide): with an explanation on every option
- [CT-GenAI mock exams](https://www.savemycert.com/mocks/istqb-testing-with-generative-ai/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide): full-length and timed
- [CT-GenAI cheat sheet](https://www.savemycert.com/cheat-sheet/istqb-testing-with-generative-ai/?utm_source=github&utm_medium=readme&utm_campaign=ct-genai-study-guide): the key facts on one page
- [All certification study guides](https://github.com/savemycert/certification-study-guides)

## Contributing

Spotted an error or an out-of-date fact? [Open an issue](../../issues) with the topic and a link to the official source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and disclaimer

This guide is licensed under [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you credit **SaveMyCert** with a link to https://www.savemycert.com/.

This is an independent study resource. It is not affiliated with or endorsed by ISTQB. ISTQB Certified Tester Testing with Generative AI (CT-GenAI) and CT-GenAI are trademarks of their respective owner. Exam domains and weights are taken from the official exam guide linked above.
