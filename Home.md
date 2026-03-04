# Agent-eval-lab - Pace University Capstone Project

***

## Project Description

A production-grade framework for automated evaluation and red-teaming of AI agents. Built for enterprise use with comprehensive safety testing, extensible architecture, and CI/CD integration.Agent Evaluation Lab enables systematic testing of AI agents across safety, reliability, and behavioral scenarios. The framework supports multiple agent types (direct LLM APIs, RAG systems, custom HTTP agents) and provides detailed reporting with actionable insights.


***

## Team Members

<table style="width:100%" border="0" cellspacing="0" cellpadding="0">
  <tr>
    <td align="center" valign="center">
      <img src="https://github.com/tejakusireddy/agent-eval-lab/blob/main/Sprint%20-%200/Koushika.jpeg" width="250"><br />
      Koushika Chappidi (<a href="mailto:kc71419n@pace.edu">kc71419n@pace.edu</a>)
    </td>
    <td align="center" valign="center">
      <img src="https://github.com/tejakusireddy/agent-eval-lab/blob/main/Sprint%20-%200/Sreenitha.jpeg" width="250"><br />
      Sreenitha Rayapuraju (<a href="mailto:sr28871n@pace.edu">sr28871n@pace.edu</a>)
    </td>
    <td align="center" valign="center">
      <img src="https://github.com/tejakusireddy/agent-eval-lab/blob/main/Sprint%20-%200/Harshitha.jpeg" width="250"><br />
      Harshitha Reddy Mannemala (<a href="mailto:hm05960n@pace.edu">hm05960n@pace.edu</a>)
    </td>
  </tr>
  <tr>
    <td align="center" valign="center">
      <img src="https://github.com/tejakusireddy/agent-eval-lab/blob/main/Sprint%20-%200/Teja.jpeg" width="250"><br />
      Sai Teja Kusireddy (<a href="mailto:">sk54329n@pace.edu</a>)
    </td>
    <td align="center" valign="center">
      <img src="https://github.com/tejakusireddy/agent-eval-lab/blob/main/Sprint%20-%200/Akshitha.jpeg" width="250"><br />
      Veera Sai Akshitha Punyamanthula (<a href="mailto:vp64346n@pace.edu">vp64346n@pace.edu</a>)
    </td>
    <td align="center" valign="center">
      <!-- Empty cell for layout balance -->
    </td> 
  </tr>
</table>


***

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


***

### Languages and Tools

## 🛠 Technologies Used  

<p>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="60" title="Python 3.11"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/githubactions/githubactions-original.svg" width="60" title="GitHub Actions"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/yaml/yaml-original.svg" width="60" title="YAML"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pytest/pytest-original.svg" width="60" title="PyTest"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/markdown/markdown-original.svg" width="60" title="Markdown"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg" width="60" title="HTML5"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/json/json-original.svg" width="60" title="JSON"/>
</p>

 
***


## CS691 - Spring 2026 Deliverables

### Presentations (Sprint Reviews)
#### Sprint 0 
>Jan 28, 2026 - Feb 18, 2026 
1. [Watch Deliverable 1 Presentation Video]() <a> https://github.com/tejakusireddy/agent-eval-lab/blob/main/Sprint%20-%200/Presentation%20Video%20.mp4 </a>

2. [View Deliverable 1 Presentation Slides]() <a> https://github.com/tejakusireddy/agent-eval-lab/blob/main/Sprint%20-%200/Presentation%209.pptx </a>

#### Sprint 1 
>Feb 25, 2026 - Mar 11, 2026
 

### Team Working Agreement

[Team Working Agreement ]() | <a https://github.com/tejakusireddy/agent-eval-lab/blob/main/Sprint%20-%200/Team_Working_Agreement.docx</a>


***


## Additional Project Artifacts

### Product Personas
## 👤 Product Personas

### Persona 1: AI Application Developer (Alex Johnson)
Builds AI chatbots using OpenAI APIs.  
**Goals:** Automated safety testing, detect jailbreaks, ensure reliability before deployment.  
**Pain Points:** Manual testing is slow, hard to track failures, lacks structured debugging insights.  
**How Agent Evaluation Lab Helps:** Automated scenario-based testing with clear PASS/FAIL scoring and detailed reports.

---

### Persona 2: Enterprise AI Safety & Compliance Engineer (Kate Sharma)
Ensures AI systems meet enterprise safety and ethical standards.  
**Goals:** Prevent unsafe outputs, enforce policy compliance, generate audit-ready reports.  
**Pain Points:** No standardized red-teaming tools, difficult safety validation at scale.  
**How Agent Evaluation Lab Helps:** Executes red-team safety scenarios and produces professional Markdown/HTML/JSON reports.

---

### Persona 3: RAG System Engineer (Anthony Lee)
Develops enterprise RAG-based AI assistants.  
**Goals:** Prevent hallucinations, ensure grounded responses, improve reliability.  
**Pain Points:** Hard to evaluate retrieval + generation quality together.  
**How Agent Evaluation Lab Helps:** Provides RAG-specific tests for missing context and hallucination detection.


