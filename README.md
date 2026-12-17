# ⚽ Player Recruitment Intelligence Agent
### AI-Powered Sports Player Scouting and Recruitment System

## 📌 Problem Statement
**Problem Statement No. 31 – The Player Recruitment Intelligence Agent**

Sports teams need to analyse large volumes of player statistics, match records, performance data, and scouting reports to identify suitable talent. Traditional scouting methods often involve manual analysis and subjective evaluations.

This project proposes an AI-powered multi-agent system that automates player performance analysis, evaluates tactical compatibility, and recommends suitable players based on team requirements.

## 🎯 Objectives
- Retrieve player statistics, match records, and scouting reports using Retrieval-Augmented Generation (RAG).
- Evaluate player performance, including scoring ability, defensive contributions, and consistency.
- Analyse player suitability based on team strategies and recruitment requirements.
- Generate ranked player recommendations.
- Provide explainable scouting insights through an interactive dashboard.

## 🤖 Proposed Solution

The system uses **Agentic AI, RAG, IBM watsonx.ai, and IBM Granite Models** to automate the player recruitment process.

It consists of four specialized agents:

| Agent | Responsibility |
|---|---|
| Player Data Agent | Retrieves player statistics, match records, and scouting reports. |
| Performance Analysis Agent | Evaluates player capabilities, strengths, weaknesses, and consistency. |
| Recruitment Recommendation Agent | Matches players with team requirements and ranks suitable candidates. |
| Scouting Insight Agent | Generates comprehensive recruitment reports and recommendations. |

## 🏗️ System Architecture

The proposed workflow follows these stages:

1. **Data Collection:** Player statistics, historical match records, and scouting reports are collected.
2. **Knowledge Base Creation:** Documents are processed, converted into embeddings, and stored in a vector database.
3. **Information Retrieval:** RAG retrieves relevant player information based on recruitment queries.
4. **Performance Analysis:**
