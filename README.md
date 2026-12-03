# Prompt Injection 101 – GenAI Security Lab

## Project Overview

This repository documents hands-on exercises and findings from the **Prompt Injection 101** module on GenAI Security Lab.

The project explores how adversarial inputs can manipulate Large Language Model (LLM) behavior, challenge instruction hierarchies, and attempt to bypass security controls. It also examines practical defense strategies for securing generative AI applications.

## Key Concepts and Attack Vectors

### 1. Direct Prompt Injection
Crafting malicious user inputs to manipulate or override a model's intended instructions, bypass guardrails, or attempt to extract hidden system prompts.

### 2. Privilege and Context Manipulation
Exploiting how LLMs process untrusted user input alongside trusted system instructions.

### 3. Verbatim Instruction Extraction
Testing how requests for exact reproduction of hidden instructions can be used in attempts to expose a model's system prompt.

### 4. Defensive Engineering
Exploring input validation, separation of trusted and untrusted context, secure handling of sensitive information, and output filtering.

## Repository Contents

- `exploits/` – Documented lab payloads, attack techniques, and bypass observations.
- `mitigations/` – Defensive strategies, remediation notes, and recommendations for hardening LLM applications.
- `screenshots/` – Evidence of completed lab exercises and results.

## Key Takeaways

- Prompt injection can manipulate model behavior.
- Untrusted input should not be treated as trusted instructions.
- Hidden prompts should not be relied upon to protect sensitive information.
- Sensitive actions require application-level authorization and security controls.

## Lab Status

Successfully completed the Prompt Injection 101 module.

**Platform:** GenAI Security Lab  
**Focus:** LLM security, prompt injection, attack techniques, and defensive engineering.
