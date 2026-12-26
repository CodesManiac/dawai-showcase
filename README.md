# Dawai — AI-Powered Learning Companion

**Designed to help learners understand, not just summarise.**

Dawai is an AI-powered learning companion designed to transform study materials into structured, accessible and engaging learning experiences.

## The problem

Traditional study materials can be lengthy, complex and overwhelming. While many AI tools focus on summarisation, summarising information is not necessarily the same as helping someone understand it.

Dawai is being built to bridge that gap.

## Core capabilities

- Course and study pack management.
- Document ingestion and source processing.
- Source-grounded learning plan generation.
- Structured lessons with explanations, analogies and worked examples.
- Verified citations and source traceability.
- Generation coverage indicators.
- Interrupted generation recovery.

## Technology stack

| Layer | Technology |
|---|---|
| Frontend | Next.js, React, TypeScript |
| Styling | Tailwind CSS |
| Backend | Next.js server-side architecture |
| Database | PostgreSQL, Supabase |
| Authentication | Supabase Auth |
| Testing | Vitest, Playwright, pgTAP |

## Engineering highlights

Dawai is being developed with an emphasis on reliability, security and responsible AI integration.

- Row-level security and user data isolation.
- Durable request deduplication.
- Concurrency protection and transaction safety.
- Checkpoint-based generation and recovery.
- AI usage governance and workload accounting.
- Verified source attribution.
- Extensive automated regression and database integration testing.

## Development status

🚧 **Currently in active development.**

The generation pipeline has been implemented and tested locally using deterministic AI fixtures. Production AI execution remains disabled pending further verification.

Future capabilities include:

- Audio-based learning and text-to-speech.
- Interactive AI tutoring.
- Quizzes and knowledge assessments.
- Personalised learning experiences.

## Development journal

Insights and experiences from building Dawai:

- [841 Tests Passed, but My AI Coding Agent Forgot We Were Speaking English](https://dev.to/codesmaniac/841-tests-passed-but-my-ai-coding-agent-forgot-we-were-speaking-english-42al)

## About this repository

This repository serves as the public product and engineering showcase for Dawai. The application source code is maintained privately.

## Author

**Joy Ajiboye — Software Engineer**

- [Portfolio](https://joyajiboye.com/)
- [LinkedIn](https://www.linkedin.com/in/joy-ajiboye/)
- [GitHub](https://github.com/CodesManiac)
- [DEV Community](https://dev.to/codesmaniac)
