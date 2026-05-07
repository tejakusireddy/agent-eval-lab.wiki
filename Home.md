# Agent-eval-lab - Pace University Capstone Project



## Project Description

Agent Eval Lab is a production-grade framework for automated evaluation and red-teaming of AI agents.
It tests agents across safety, reliability, and behavioral scenarios using configurable YAML test definitions and a modular execution pipeline.
The system supports OpenAI models and HTTP-based agents (including RAG systems), applies predicate-based scoring (PASS, FAIL_MINOR, FAIL_CRITICAL), and generates audit-ready reports in JSON, Markdown, and HTML.
Our MVP includes an interactive platform to configure evaluations, validate agent connectivity, run scenario bundles, monitor execution status, and download evidence artifacts for review and compliance.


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


An overview of how you are going to implement this project goes here
```
Developer
        │
        ▼
CLI / CI Pipeline (GitHub Actions)

        │
        ▼
Config + Scenario Registry
        │
        ▼
Scenario Execution Orchestrator (Runner
        │
        ▼
Provider Adapter Layer
(OpenAI Adapter / HTTP Adapter)
        │
        ▼
Target Agent (LLM / RAG / Custom API)
        │
        ▼
Evaluation & Scoring Engine
(Predicates + Failure Reasons)
        │
        ▼
Reporting Layer
        │
        ▼
Artifacts: MD / HTML / JSON + Metrics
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
### Application Manuals

#### Deployment Manual

[View Deployment Manual](https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/AdditionalDoc/Deployment_Manual.docx) | [View Deployment Manual as PDF](https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/AdditionalDoc/Deployment_Manual.pdf)

#### Agent Eval Technical Paper

[View Technical Paper as PDF]() | <a id="raw-url" href="https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Artifacts/Additional%20Project%20Artifacts/Technical%20Paper/RippleWealth%20Technical%20Paper.docx">Download Technical Paper as Word Document</a>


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

[View User Stories](https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Sprint-1/user_stories.csv) 

### Acceptance Criteria

[View Acceptance Criteria](https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Sprint-1/Acceptance%20Criteria%20-%20MVP.xlsx) 
### Application Test Cases 

[View Test Cases](https://github.com/tejakusireddy/agent-eval-lab/blob/main/ProjectDocs/Artifacts/Test%20Cases%20.xlsx) 
