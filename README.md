# AI Startup Research Analyst

An autonomous multi-agent startup research system built with **CrewAI** that transforms a startup idea into a complete business research report in only **5 minutes!!!**.

Instead of spending days researching your market, competitors, finances, and business strategy, simply provide your startup idea and let the AI research team do the work for you.

The system uses **Qwen3:8B running locally through Ollama** and a team of specialized AI agents to generate a comprehensive startup analysis and a professional business plan report.

## Why This Project?

Launching a startup requires extensive research:

* Market analysis
* Competitor research
* Financial planning
* SWOT analysis
* Business strategy

This process often takes days or even weeks.

This project automates the entire workflow and generates a structured startup research report in only **5 minutes**, helping founders validate ideas faster and make informed business decisions.

## Features

### Market Research Agent

Analyzes the startup idea and identifies:

* Target market
* Customer segments
* Market size
* Growth opportunities
* Customer pain points
* Industry trends

### Competitor Analysis Agent

Researches competitors and discovers:

* Competitor names
* Pricing models
* Strengths
* Weaknesses
* Market gaps
* Competitive opportunities

### Financial Projection Agent

Estimates:

* Startup cost
* Monthly operating cost
* Expected first-year revenue
* Break-even period
* Required funding
* ROI estimate

### SWOT Analysis Agent

Generates a strategic analysis of:

* Strengths
* Weaknesses
* Opportunities
* Threats

### Business Plan Agent

Acts as the CEO and combines all previous analyses into a professional business plan that includes:

* Executive Summary
* Customer Segments
* Revenue Model
* Go-To-Market Strategy
* Growth Roadmap
* Final Recommendation

The final output is generated as a responsive HTML report styled with Bootstrap.

## Architecture

```text
Startup Idea
      │
      ▼
Market Research Agent
      │
      ▼
Competitor Analysis Agent
      │
      ▼
Financial Projection Agent
      │
      ▼
SWOT Analysis Agent
      │
      ▼
Business Plan Agent
      │
      ▼
Professional HTML Business Report
```

## Technology Stack

* CrewAI
* Ollama
* Qwen3:8B
* Tavily Search
* Pydantic
* Python

## Model

This project uses:

* Qwen3:8B
* Running locally through Ollama

Benefits:

* No OpenAI API costs
* Runs locally
* Faster experimentation

## Example Input

```text
I want to build an AI-powered call center startup in Egypt.
```

## Example Output

<img width="1899" height="855" alt="image" src="https://github.com/user-attachments/assets/3ed3d7f9-7f71-443f-a8c0-060e7ae6b232" />
<img width="1894" height="885" alt="image" src="https://github.com/user-attachments/assets/713453d4-c9cb-4579-ad46-ba424d95d8d8" />
<img width="1779" height="794" alt="image" src="https://github.com/user-attachments/assets/eb807924-7e34-49b4-a6bd-8e1e80327270" />

