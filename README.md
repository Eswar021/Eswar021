<!-- Profile for github.com/Eswar021 -->
<div align="center">
  <h1>Eswara Manikanta Perumalla</h1>
  <p><strong>Applied AI · Backend · Data Engineering</strong></p>
  <p>Chennai, India</p>
  <p><a href="#start-here">Explore projects</a> &nbsp;·&nbsp; <a href="https://eswar021.github.io/Manikanta-DataScientist/">Portfolio</a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/eswar021/">LinkedIn</a></p>
</div>

I build Python APIs, data pipelines and AI workflows that turn messy inputs into a report, a chart, a script or a next action. I like figuring out where a model helps and where a rule gives a more dependable answer.

## Start here

### [AI News Pipeline](https://github.com/Eswar021/ai-news-pipeline)

A Python pipeline that turns news and research into video scripts. It groups related coverage before asking an LLM to analyze the sources, so the script starts from the evidence for a story.

```mermaid
flowchart LR
    accTitle: AI News Pipeline
    accDescr: The pipeline collects news and research, groups related stories, runs LLM analysis, and produces video scripts.
    collect["Collect sources"] --> group["Group stories"]
    group --> analyze["Analyze with an LLM"]
    analyze --> write["Write scripts"]
```

[Architecture](https://github.com/Eswar021/ai-news-pipeline#architecture) · [Output formats](https://github.com/Eswar021/ai-news-pipeline#output)

### More projects

- **[Multi-Agent Data Analyst](https://github.com/Eswar021/Autonomous-Multi-Agentic-system-AI-Data-Analyst-Public)** turns a CSV, Excel, or Parquet file into an analysis plan, KPIs and charts. The workflow saves generated code and run artifacts for inspection.
- **[Autonomous AI Web Developer](https://github.com/Eswar021/Autonomous_AI_WebDeveloper)** is a prototype that generates websites from plain-language requests and supports iterative edits. [Example outputs](https://github.com/Eswar021/WEB-DEV-AI_Autonomous_AI_WebDeveloper_Project_Showcase/tree/main/showcase) · [Architecture diagram](https://github.com/Eswar021/WEB-DEV-AI_Autonomous_AI_WebDeveloper_Project_Showcase/blob/66edc6573e99e11b32891f822c4bdc565a79f36c/project-media/diagrams/WEB-DEV%20AI%20Architecture%20V4.png)
- **[AI Equity Research Agent](https://github.com/Eswar021/ai-equity-research-agent)** extracts company signals from market research and organizes the evidence with source links.

These are independent projects I’m continuing to develop.

## At FIS

As a Technology Analyst, I work on prepaid payments and internal AI systems. I took a leadership intelligence platform through internal deployment and worked across its APIs, data, output evaluation and Streamlit interface. The platform runs nine LangGraph agent endpoints on Azure Functions. I also build PySpark pipelines in Databricks and developer tools with FastAPI and MCP.

**Tools I use:** Python · SQL · LangGraph · FastAPI · Spark/PySpark · Databricks · Azure · AWS
