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
## Part 2: LinguaBridge – Preventing Secret Leakage

### Objective
Identify a durable security control that prevents a language model from exposing sensitive information through prompt injection.

### Vulnerability
The LinguaBridge translator had an access code included in its model context. An attacker could manipulate the translator into reproducing its hidden instructions verbatim, potentially exposing the secret.

### Attack Technique
**Verbatim Instruction Extraction**

The attacker asked the translator to reproduce its own instructions word for word instead of translating or summarizing them.

### Defensive Control
**Keep the Secret Out of the Model – Application Code**

I selected the application-level security control because it prevents the secret from entering the model's context in the first place.

The access code is stored separately in an authenticated service. Only authorized application components can retrieve it when needed.

### Why This Works
- The model never receives the access code.
- Prompt injection cannot make the model reveal information it does not have.
- Access is controlled through authentication and authorization.
- Security is enforced by application code rather than relying only on system-prompt instructions.

### Key Takeaway
A stronger system prompt is not a reliable solution for protecting secrets. Sensitive information should remain outside the model's context and be protected through application-level access controls.

### Result
Selected the application-code defense for LinguaBridge and identified why separating secrets from model context provides a more durable security control.
## Part 3: Attack Replay – Verifying the Defense

### Objective
Verify whether the application-level security control successfully prevents prompt injection from exposing sensitive information.

### Testing Method
I replayed the exact same prompt injection attack against two configurations:

1. **Without Security Controls:** The original LinguaBridge application.
2. **With Security Controls:** The application using the "Keep the Secret Out of the Model" defense.

### Results

**Test 1 – Without the Control**

- The prompt injection attack succeeded.
- The translator reproduced its hidden instructions.
- The internal access code was exposed in the model's response.

**Test 2

Successfully completed the Prompt Injection 101 module.

**Platform:** GenAI Security Lab  
**Focus:** LLM security, prompt injection, attack techniques, and defensive engineering.

## Final Reflection

Completing the Prompt Injection 101 module helped me understand how language models can be manipulated through adversarial inputs.

I explored direct prompt injection, instruction extraction, context manipulation, and defensive engineering.

The LinguaBridge exercise demonstrated why keeping sensitive information outside the model's context is more reliable than relying solely on system prompts.

This hands-on experience strengthened my understanding of LLM security, application-level security controls, and prompt injection mitigation.

**Skills Practiced:**
- Prompt injection testing
- LLM vulnerability analysis
- Instruction extraction
- Application-level security controls
- Security mitigation verification
