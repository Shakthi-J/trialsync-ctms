# TrialSync CTMS
A full-stack agentic clinical trial management system powered by FastAPI, PostgreSQL, and Anthropic's Claude API.

What it does
TrialSync is a web-based clinical trial management system that uses an AI agent to assist with the operational side of running clinical trials. Instead of manually tracking trial schedules, documents, and protocol tasks, the system delegates those decisions to an LLM-powered agent that interprets inputs and responds with structured actions.
It is designed to simulate how a real CTMS could integrate agentic AI, where the LLM is not just answering questions but actively driving workflow logic.

How it works

User submits a trial-related request via the frontend or API, for example, scheduling a visit, flagging a document, or checking protocol status.
FastAPI receives the request and routes it to the agent layer.
The Claude API interprets the request in the context of the trial - understanding intent, extracting relevant parameters, and deciding what action to take.
The agent executes the action, writing to or reading from the PostgreSQL database, updating trial records, or returning a structured response.
The result is returned to the user in a clean, readable format.

The system is stateful - meaning the database persists trial data across sessions, so the agent always operates on real, up-to-date context.

Built with

FastAPI - backend and REST API
PostgreSQL - persistent data storage
Anthropic Claude API - agentic reasoning and workflow orchestration
Python - core application logic
