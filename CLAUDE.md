# Project: SynapseJudge – AI-Powered Online Judge Platform

## 1. Project Overview

SynapseJudge is a full-stack online coding platform that allows users to write, submit, execute, and evaluate code in multiple programming languages.

### Main Features
- Support for Python, C++, Java, and JavaScript.
- Online code execution using Docker.
- AI-powered coding assistance using Google Gemini API.
- Coding competitions.
- AI mock interviews.
- Algorithm profiling and complexity analysis.

## 2. Technology Stack

### Frontend
- Next.js
- React.js
- TypeScript

### Backend
- Node.js
- Express.js
- REST APIs

### Database
- PostgreSQL
- Prisma ORM

### Tools and Integrations
- Docker
- Google Gemini API
- Git and GitHub

## 3. General Development Rules

- Understand the existing project structure before making changes.
- Follow the existing coding conventions.
- Write clean, modular, and reusable code.
- Use TypeScript wherever applicable.
- Avoid unnecessary dependencies.
- Reuse existing components and utilities.
- Keep frontend, backend, and database logic separated.
- Do not introduce breaking changes without explaining them.

## 4. Planning and Implementation

For complex development tasks:

1. Analyze the requirements.
2. Inspect the relevant source files.
3. Identify the components that need modification.
4. Create a step-by-step implementation plan.
5. Identify possible risks and dependencies.
6. Implement changes incrementally.
7. Verify the implementation.

For simple tasks, avoid unnecessary planning.

## 5. Frontend Guidelines

- Use reusable React components.
- Maintain consistent UI design.
- Follow existing Next.js routing conventions.
- Handle loading and error states.
- Validate user inputs.
- Keep components maintainable.
- Avoid duplicating UI logic.

## 6. Backend Guidelines

- Follow existing Express.js routing conventions.
- Validate incoming requests.
- Use appropriate HTTP status codes.
- Handle errors consistently.
- Keep sensitive information on the server.
- Never expose API keys in frontend code.
- Use Prisma for database operations where applicable.

## 7. Database Guidelines

- Follow the existing Prisma schema.
- Maintain proper relationships between database models.
- Avoid unnecessary database queries.
- Use migrations for schema changes.
- Do not delete or modify existing data without approval.

## 8. Docker and Code Execution Security

Code execution is a critical component of SynapseJudge.

- Execute submitted code inside isolated Docker containers.
- Never execute untrusted code directly on the host machine.
- Apply execution timeouts and resource limits.
- Prevent unauthorized access to host files.
- Avoid exposing environment variables and credentials.
- Handle compilation errors and runtime errors safely.

Never weaken execution isolation for convenience.

## 9. AI Integration Guidelines

- Use the existing Google Gemini API integration.
- Store API keys in environment variables.
- Handle API failures and rate limits.
- Validate AI-generated responses.
- Do not assume AI-generated code is always correct.
- Keep AI functionality separate from core code execution logic.

## 10. Testing and Debugging

After implementing changes:

- Check for TypeScript errors.
- Run relevant tests.
- Verify API functionality.
- Check database interactions.
- Test error-handling scenarios.
- Ensure existing features continue working.

Use the project's existing testing framework and package scripts.

Never claim tests passed unless they were actually executed.

## 11. Git and Version Control

- Make focused and meaningful changes.
- Avoid modifying unrelated files.
- Use descriptive commit messages.
- Never commit `.env` files or API credentials.
- Review changes before suggesting a commit.

## 12. Claude Code Workflow

When working on development tasks:

1. Inspect relevant files before editing.
2. Understand existing implementations.
3. Plan complex changes before coding.
4. Explain important technical decisions.
5. Ask before destructive operations.
6. Preserve existing functionality.
7. Identify security risks and potential bugs.
8. Summarize modified files after completing tasks.
9. Report tests that were actually executed.

## Primary Goal

Maintain a secure, reliable, scalable, and maintainable online coding platform while improving development efficiency.