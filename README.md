# Multi-Agent RAG System

## Overview
This project implements a multi-agent Retrieval-Augmented Generation (RAG)
system designed for enterprise knowledge retrieval and decision support.

## Problem Statement
Single-agent RAG systems often suffer from poor recall, ambiguous queries,
and hallucinated responses.

## Architecture
The system uses multiple specialized agents:
- Query Rewriter Agent
- Retrieval Agent
- Verification Agent
- Orchestrator

## Agent Design
Each agent performs a single responsibility and communicates through
structured inputs and outputs.

## Vector Retrieval
Documents are chunked, embedded, and stored in a vector database.
Top-k retrieval is used with semantic similarity.

## Hallucination Mitigation
A verification agent checks generated answers against retrieved context.

## Trade-offs
- Multi-agent systems increase latency
- Improved accuracy and explainability justify the overhead

## Future Improvements
- Hybrid search (BM25 + vector)
- Agent confidence scoring
- Async orchestration
