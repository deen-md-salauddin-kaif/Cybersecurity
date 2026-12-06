# Day 6 – AI in Cybersecurity: LLMs and AI Assistants

## Overview

In this room, I explored how Large Language Models (LLMs) can support cybersecurity tasks using AI assistants.

The practical exercises focused on using AIDE (AI Investigation and Detection Engine) to analyse phishing emails and perform security research. I also explored how LLMs generate text, how Transformer architecture works, and why AI-generated information should always be verified.

## Learning Objectives

- Understand what Large Language Models (LLMs) are.
- Learn how AI assistants can support cybersecurity investigations.
- Analyse suspicious emails using AI.
- Understand multi-stage prompting for security research.
- Learn about Next-Token Prediction.
- Understand the Transformer architecture.
- Identify AI Hallucinations and their security risks.

## Key Concepts

### 1. Large Language Model (LLM)

A Large Language Model is an AI model trained on large amounts of text data. It learns language patterns and generates human-like responses.

Examples:
- ChatGPT
- Claude
- Microsoft Copilot
- Google Gemini

### 2. AIDE – AI Investigation and Detection Engine

AIDE is an AI assistant used in McSkidy's Security Operations Center (SOC).

It helps with:
- Phishing email analysis.
- Security investigations.
- Threat analysis.
- Security research.

### 3. AI-Based Phishing Email Analysis

I analysed a suspicious email using AIDE to identify potential phishing indicators.

**Identified red flags:**
- Lookalike sender domain (`warevile.thm` instead of `wareville.thm`).
- Unrealistic holiday offer.
- Urgent deadline to encourage quick action.
- Suspicious and unfamiliar URL.

**Prompt used:**

```text
I will send you an email. Analyse whether it is phishing and explain why.
```

AI can help identify suspicious email characteristics quickly, but its findings should be verified before making security decisions.

### 4. Multi-stage Prompting for Security Research

I explored how asking questions step by step helps an AI assistant provide more useful security research.

**Prompts used:**

```text
What is Wareville Harbour?
```

```text
What services are most critical to protect there?
```

```text
How can attackers exploit each of these services?
```

This approach helps understand the environment, identify critical services, and investigate potential security threats before planning protection measures.

### 5. Next-Token Prediction

Next-Token Prediction is the process through which an LLM predicts the next token based on the previous context.

The model generates text one token at a time until the response is complete.

A token can represent a complete word, part of a word, or another text unit.

### 6. Transformer Architecture

Transformer is a neural network architecture widely used in modern LLMs.

It uses an attention mechanism to identify relationships between different tokens in the input.

This helps models process context and generate coherent responses.

### 7. AI Hallucination

AI Hallucination occurs when an AI model generates incorrect or made-up information that sounds convincing.

**Examples:**
- Providing a non-existent phone number.
- Suggesting an incorrect command.
- Generating inaccurate security recommendations.
- Providing unsupported technical information.

AI-generated information should always be checked against trusted sources and official documentation.

### 8. ELF – Everyday Language Friend

ELF is another AI assistant used in the lab to demonstrate everyday applications of LLM technology.

**Prompt used:**

```text
Write a short out-of-office message for the Christmas period.
```

This demonstrated how LLMs can generate natural-language content for ordinary tasks beyond cybersecurity.

## Practical Tasks

- Used AIDE to analyse a suspicious phishing email.
- Identified suspicious sender information, urgency, and an unfamiliar URL.
- Used multi-stage prompting to research Wareville Harbour.
- Explored how LLMs generate text through Next-Token Prediction.
- Learned the basics of Transformer architecture.
- Used ELF to generate an out-of-office message.
- Studied AI Hallucination and its potential risks.

## Tools and Technologies

- TryHackMe
- AIDE – AI Investigation and Detection Engine
- ELF – Everyday Language Friend
- Large Language Models (LLMs)
- Transformer Architecture
- AI Prompting




## Cybersecurity Relevance

LLMs can support security professionals by analysing suspicious emails, summarising security information, and assisting with threat investigations.

However, AI-generated responses are not always accurate. Security analysts must verify important information, review evidence, and avoid blindly trusting AI recommendations.

Understanding both the capabilities and limitations of AI is essential for using it responsibly in cybersecurity.

## Key Takeaways

- LLMs generate text using learned language patterns.
- Next-Token Prediction is a core text-generation mechanism.
- Transformer architecture uses attention mechanisms.
- Multi-stage prompting improves the research process.
- AI can assist with phishing analysis and security research.
- AI Hallucination makes independent verification important.

## Conclusion

This lab introduced me to the practical applications of Large Language Models in cybersecurity. I learned how AI assistants can support phishing email analysis and security research, explored Next-Token Prediction and Transformer architecture, and understood the risks of AI Hallucination.

The main lesson is that AI is a useful assistant for cybersecurity professionals, but its output must always be critically evaluated and verified.

