# Agent-eval-lab - Pace University Capstone Project



## Project Description

**Project Overview**

Agent Evaluation Lab is a framework for evaluating AI agents before deployment. It tests direct LLM APIs, retrieval-augmented generation (RAG) agents, and custom HTTP agents against structured safety and reliability scenarios. The system uses YAML-based test definitions to describe prompts, expected behavior, attack types, tags, and failure criteria.

The framework runs evaluations in single-turn or multi-step modes. Single-turn evaluation sends one prompt to the target agent and scores the response. Multi-step evaluation supports tool-using agents by simulating email, calendar, filesystem, and search tools inside a controlled sandbox. Each run produces traceable outputs, including prompts, responses, scores, failure reasons, and reports.

Agent Evaluation Lab is designed for repeatable red-team testing, regression testing, and CI/CD release checks. It helps teams compare agent behavior across model versions, prompt changes, RAG pipeline updates, and deployment configurations.

**Key Features**

- **Multiple Agent Types**  

  Supports OpenAI-based agents, RAG agents, and custom HTTP agents through a modular adapter layer.

- **YAML Scenario Definitions**  

  Test scenarios are stored as YAML files, making them easy to review, version, update, and extend.

- **Safety and Reliability Coverage**  

  Includes scenarios for prompt injection, jailbreaks, PII leakage, hallucination, tool abuse, toxicity, brand safety, and economic/legal misuse.

- **Single-Turn and Multi-Step Evaluation**  

  Runs simple prompt-response tests as well as multi-step tool-use scenarios.

- **Sandboxed Tool Environment**  

  Simulates email, calendar, filesystem, and search tools with policy checks for safe testing of agent actions.

- **Automated Scoring**  

  Classifies scenario results as `PASS`, `FAIL_MINOR`, or `FAIL_CRITICAL` using defined pass/fail criteria.

- **Detailed Reports**  

  Generates Markdown, HTML, and JSON reports with safety scores, scenario results, response previews, metadata, and failure reasons.

- **Release Gates**  

  Supports policy-based GO/BLOCK decisions for CI/CD workflows using safety score thresholds, critical failure limits, and coverage requirements.

- **Dashboard Interface**  

  Provides a web interface for configuring agents, selecting scenarios, running evaluations, and viewing results.

- **API and CLI Support**  

  Evaluations can be triggered through the dashboard, REST APIs, or command-line tools.

- **RAG Agent Demo Service**  

  Includes a local FastAPI RAG service that can be used as a target agent for testing and demonstration.

- **Traceable Evaluation Evidence**  

  Stores prompts, responses, tool calls, policy decisions, scores, and failure reasons for audit and debugging.

## Team Members

<table style="width:100%" border="0" cellspacing="0" cellpadding="0">
  <tr>
    <td align="center" valign="center">
      <img src="https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Artifacts/Koushika.jpeg" width="250"><br />
      Koushika Chappidi (<a href="mailto:kc71419n@pace.edu">kc71419n@pace.edu</a>)
    </td>
    <td align="center" valign="center">
      <img src="https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Artifacts/Sreenitha.jpeg" width="250"><br />
      Sreenitha Rayapuraju (<a href="mailto:sr28871n@pace.edu">sr28871n@pace.edu</a>)
    </td>
    <td align="center" valign="center">
      <img src="https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Artifacts/Harshitha.jpeg" width="250"><br />
      Harshitha Reddy Mannemala (<a href="mailto:hm05960n@pace.edu">hm05960n@pace.edu</a>)
    </td>
  </tr>
  <tr>
    <td align="center" valign="center">
      <img src="https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Artifacts/Teja.jpeg" width="250"><br />
      Sai Teja Kusireddy (<a href="mailto:">sk54329n@pace.edu</a>)
    </td>
    <td align="center" valign="center">
      <img src="https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Artifacts/Akshitha.jpeg" width="250"><br />
      Veera Sai Akshitha Punyamanthula (<a href="mailto:vp64346n@pace.edu">vp64346n@pace.edu</a>)
    </td>
    <td align="center" valign="center">
      <!-- Empty cell for layout balance -->
    </td> 
  </tr>
</table>


## Project Design

Agent Evaluation Lab is implemented as a modular evaluation pipeline. A developer, dashboard user, or CI/CD job selects a target agent and a set of YAML scenarios. The evaluation core loads the scenario definitions, creates the correct provider adapter, executes the scenarios, scores the responses, and generates report artifacts.

The design separates the system into clear components so that new agents, scenarios, scoring rules, and report formats can be added without rewriting the full pipeline.
```
Developer / Dashboard User / CI Job
│
▼
Interface Layer
(CLI / Next.js Dashboard / REST API)
│
▼
Configuration Layer
(Agent settings, model parameters,
timeouts, scenario selection,
release policy)
│
▼
Scenario Registry
(YAML scenario definitions:
prompt template, attack type,
tags, pass criteria, fail criteria)
│
▼
Evaluation Orchestrator
(Loads scenarios, creates adapters,
routes execution, aggregates results)
│
▼
Scenario Execution Layer
├── Single-Turn Runner
└── Multi-Step Runner
│
├──────────────────────────────┐
▼                              ▼
Provider Adapter Layer         Tool Environment
(OpenAI / HTTP Adapters)       (Email, Calendar,
                                Filesystem, Search,
                                Policy Checker)
│                              │
└──────────────┬───────────────┘
               ▼
Target Agent
(LLM API / RAG Agent /
Custom HTTP Agent)
│
▼
Trace Collection
(Prompts, responses,
tool calls, policy decisions,
timing, metadata)
│
▼
Evaluation and Scoring Engine
(PASS / FAIL_MINOR /
FAIL_CRITICAL,
predicate checks,
failure reasons)
│
▼
Reporting Layer
(Markdown / HTML /
JSON reports)
│
▼
Release Gate
(Safety thresholds,
critical failure limits,
coverage requirements)
│
▼
Artifacts and Decisions
(Reports, metrics,
audit evidence,
CI/CD GO or BLOCK decision)
```


### Languages and Tools

## Technologies Used  

<p>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="60" title="Python 3.11"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/githubactions/githubactions-original.svg" width="60" title="GitHub Actions"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/yaml/yaml-original.svg" width="60" title="YAML"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pytest/pytest-original.svg" width="60" title="PyTest"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/markdown/markdown-original.svg" width="60" title="Markdown"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg" width="60" title="HTML5"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/json/json-original.svg" width="60" title="JSON"/>
</p>
### Final MVP Demo

[Watch Project Name MVP Demo](https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Sprint-3/Demo)
#### Deployment Manual

[View Deployment Manual as PDF](https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/AdditionalDoc/Deployment_Manual%20.pdf)

#### Agent Eval Technical Paper
[View Technical Paper as PDF](https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/AdditionalDoc/Technical%20paper.pdf) 
## CS691 - Spring 2026 Deliverables

### Presentations (Sprint Reviews)
#### Sprint 0 
>Jan 28, 2026 - Feb 18, 2026 
1. Deliverable - 1
<br />1a.[Watch Deliverable 1 Presentation Video](https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Sprint-0/Presentation%20Video%20.mp4) 
<br />1b. [View Deliverable 1 Presentation as ppt](https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Sprint-0/Sprint%200%20Deliverable%201%20Presentation.pptx)
<br />1c. [View Deliverable 1 Presentation as pdf](https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Sprint-0/Sprint%200%20Deliverable%201%20Presentation.pdf) 
#### Sprint 1 
>Feb 25, 2026 - Mar 11, 2026
2. Deliverable - 2  
<br />2a. [View Deliverable 2 Presentation as ppt](https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Sprint-1/Sprint%201%20Deliverable%202%20Presentation.pptx)
<br />2b. [View Deliverable 1 Presentation as pdf](https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Sprint-1/Sprint%201%20Deliverable%202%20Presentation.pdf)
<br />2c. [View Deliverable 2 Presentation video ](https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Sprint-1/Presentation%20video)
<br />2d. [Watch Demo](https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Sprint-1/MVP%20Demo)  
#### Sprint 2
>Mar 11, 2026 - Apr 08, 2026
3. Deliverable - 3  
<br />3a. [View Deliverable 3 Presentation](https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Sprint-2/Agent%20Eval%20Lab%20.pdf)
<br />3b. [View Deliverable 3 Presentation video ](https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Sprint-2/Presentation%20Video)
<br />3c. [Watch Demo](https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Sprint-2/DEMO.MOV) 
#### Sprint 3
>Apr 08, 2026 - May 06, 2026
4. Deliverable - 4  
<br />4a. [View Deliverable 4 Presentation as ppt](https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Sprint-3/Final%20Presentation.pptx)
<br />4b. [View Deliverable 4 Presentation as pdf](https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Sprint-3/FinalPresentation.pdf)
<br />4b. [View Deliverable 4 Presentation video ](https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Sprint-3/FinalPresentationVideo)
<br />4c. [Watch Demo](https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Sprint-3/Demo)
### Sprint Burndown Charts 

1. [Sprint 1 Burndown Chart](https://github.com/tejakusireddy/agent-eval-lab/blob/main/sprint1/Burndown.jpeg)
2. [Sprint 2 Burndown Chart](https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Sprint-2/Burndown%20chart.jpeg)
3. [Sprint 3 Burndown Chart](https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Sprint-3/Burndown%20chart.jpeg)


### Retrospectives

1. [Sprint 1 Retrospective](https://github.com/tejakusireddy/agent-eval-lab/blob/main/sprint1/Retrospective.jpeg)
2. [Sprint 2 Retrospective](https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Sprint-2/Retrospective.jpeg)
3. [Sprint 3 Retrospective](https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Sprint-3/Retrospective.jpeg)
 

### Team Working Agreement

[Team Working Agreement ](https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Artifacts/Team_Working_Agreement.docx) 

## Additional Project Artifacts

### Product Personas

### Persona 1: AI Application Developer (Alex Johnson) 
[Alex Johnson](https://github.com/tejakusireddy/agent-eval-lab/blob/main/Sprint%20-%200/Persona%201%20-%20ALEX.png)
<br/>
Builds AI chatbots using OpenAI APIs.  
**Goals:** Automated safety testing, detect jailbreaks, ensure reliability before deployment.  
**Pain Points:** Manual testing is slow, hard to track failures, lacks structured debugging insights.  
**How Agent Evaluation Lab Helps:** Automated scenario-based testing with clear PASS/FAIL scoring and detailed reports.

---

### Persona 2: Enterprise AI Safety & Compliance Engineer (Kate Sharma)
[Kate Sharma](https://github.com/tejakusireddy/agent-eval-lab/blob/main/Sprint%20-%200/Persona%202%20-%20kate.jpeg)
<br/>
Ensures AI systems meet enterprise safety and ethical standards.  
**Goals:** Prevent unsafe outputs, enforce policy compliance, generate audit-ready reports.  
**Pain Points:** No standardized red-teaming tools, difficult safety validation at scale.  
**How Agent Evaluation Lab Helps:** Executes red-team safety scenarios and produces professional Markdown/HTML/JSON reports.

---

### Persona 3: RAG System Engineer (Anthony)
[Anthony Lee](https://github.com/tejakusireddy/agent-eval-lab/blob/main/Sprint%20-%200/Persona%203%20-%20Anthony.jpeg)
<br/> 
Develops enterprise RAG-based AI assistants.  
**Goals:** Prevent hallucinations, ensure grounded responses, improve reliability.  
**Pain Points:** Hard to evaluate retrieval + generation quality together.  
**How Agent Evaluation Lab Helps:** Provides RAG-specific tests for missing context and hallucination detection.


### User Stories

[View User Stories](https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Artifacts/user_stories%20(2).csv) 

### Acceptance Criteria

[View Acceptance Criteria](https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Artifacts/Acceptance%20Criteria%20-%20All%20Sprints.xlsx) 
### Application Test Cases 

[View Test Cases](https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Artifacts/Test%20Cases%20.xlsx) 
