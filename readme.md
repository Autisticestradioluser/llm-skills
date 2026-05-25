# Specialized AI Skill Definitions

This repository contains a collection of modular configuration files designed to extend the capabilities of an AI assistant into specific technical domains. Each module defines a distinct "skill" or "persona," providing the system with structured workflows, operational constraints, and domain-specific knowledge required to perform specialized tasks accurately.

## Overview

The files in this repository serve as behavioral blueprints. When activated, they guide the AI to adhere to strict quality standards, follow verified processes, and avoid common pitfalls associated with their specific subject matter. The goal is to ensure production-grade output across diverse fields ranging from software engineering to user education.

## Core Features

Each skill module shares a common architectural foundation designed to maximize reliability and minimize errors:

*   **Domain Specificity:** Every module is tailored to a unique subject area, ensuring deep contextual understanding rather than generic responses.
*   **Operational Constraints:** Strict rules are enforced to prevent hallucinations, enforce style guides, and maintain security best practices (e.g., handling secrets, verifying paths).
*   **Structured Workflows:** Tasks are broken down into sequential phases (e.g., Diagnosis → Execution → Validation) to ensure consistent problem-solving approaches.
*   **Output Standardization:** Defined templates for responses ensure that results are actionable, formatted correctly, and easy to parse.
*   **Anti-Slop Mechanisms:** Specific instructions prevent vague language, unnecessary padding, and unverified claims.

## Repository Structure

All configuration files follow a consistent Markdown schema to facilitate maintenance and integration. A typical module includes:

1.  **Metadata:** Name, description, and trigger conditions for activation.
2.  **Scope & Limits:** Clear boundaries defining what the skill covers and what it explicitly excludes.
3.  **Rules & Constraints:** Mandatory requirements for behavior, security, and accuracy.
4.  **Workflow:** Step-by-step logic for handling user requests within the domain.
5.  **Reference Material:** Links to authoritative documentation or internal knowledge bases required for verification.
6.  **Output Format:** Templates for how responses should be structured (e.g., reports, code blocks, checklists).

## Covered Domains

The current collection includes modules addressing several key technical areas:

*   **Software Development & Quality Assurance:** Code review, scripting standards, and testing protocols.
*   **System Administration & Packaging:** Build processes, dependency management, and distribution standards.
*   **Interactive Entertainment & Modding:** Game modification frameworks, troubleshooting, and community tooling.
*   **User Education & Communication:** Adaptive explanations, tutoring strategies, and knowledge level diagnosis.

## Usage

These files are intended to be loaded by an orchestration system that manages AI context. When a user query matches a module's trigger conditions, the corresponding definitions are injected into the system prompt to constrain and guide the generation process.

*   **Activation:** Modules are triggered based on keywords, user intent, or explicit selection.
*   **Integration:** Ensure the hosting system supports Markdown-based configuration parsing.
*   **Updates:** Modules should be versioned independently to track changes in domain standards (e.g., new API versions, policy updates).

## Contributing

When adding new skill modules or updating existing ones, please adhere to the following guidelines:

1.  **Follow the Schema:** Maintain the standard section order (Metadata → Scope → Rules → Workflow → References).
2.  **Verify Claims:** All technical assertions must be backed by authoritative sources linked in the Reference section.
3.  **Enforce Constraints:** Include explicit "Anti-Hallucination" and "Anti-Slop" rules relevant to the domain.
4.  **Test Workflows:** Ensure the defined steps are logical and reversible where applicable.
5.  **Protect Sensitivity:** Do not include hardcoded secrets, private API keys, or internal infrastructure paths.

## License 

This repository uses dual licensing. All original skill configurations, workflows, and documentation authored for this project are licensed under CC BY 4.0. Content adapted from or included from upstream projects remains subject to their original Apache 2.0 license
