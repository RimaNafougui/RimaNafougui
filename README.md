# Rima Nafougui

Computer Science student at Université de Montréal (B.Sc., expected Dec. 2028). I build full-stack platforms, AI search tools and fast C++, with tests and CI behind them.

**Looking for a Summer 2027 software engineering internship** · Montréal, QC

[Portfolio](https://rimanafougui.com) · [LinkedIn](https://linkedin.com/in/rima-nafougui) · [Email](mailto:nafouguirima@gmail.com)

## Projects

### [RCapsule](https://github.com/RimaNafougui/rcapsule) · [Live](https://rcapsule.com)

AI wardrobe platform that I built and run end to end.

- Stripe subscription billing: Checkout, customer portal, and signed webhooks with event deduplication
- 60 API routes on PostgreSQL with Row-Level Security, plus AWS Lambda image processing (Docker, ECR)
- AI outfit recommendations using OpenAI, with Claude as a fallback
- 151 tests with enforced coverage thresholds, run in GitHub Actions CI

`TypeScript` `Next.js` `PostgreSQL` `Stripe` `Redis` `AWS`

### [tagstream](https://github.com/RimaNafougui/tagstream)

C++20 stream tagger that finds company names in headlines and tags them with stock tickers.

- Matches 10,398 names at 2.1M lines/s on synthetic headlines, about 1,770x faster than a naive matcher
- Hand-written Aho-Corasick automaton; a flat transition table gave 1.77x the throughput for 28 MB more memory
- 29 tests, including property tests against a naive matcher, run in CI on Linux and macOS under AddressSanitizer and UBSan

`C++20` `CMake` `GoogleTest`

### [ArXiv RAG Research Assistant](https://github.com/RimaNafougui/ArxivSearchEngine) · [Live](https://huggingface.co/spaces/RimaNafougui/ArxivSearchEngine)

Answers research questions using the 1,200 most recent papers it has collected from arXiv.

- Daily ETL pipeline on GitHub Actions that chunks, embeds and stores papers in pgvector
- Hybrid search: vector similarity and full-text search, combined with reciprocal rank fusion
- MCP server that lets AI agents such as Claude Code search the papers
- Cut database storage by 48% with no loss in retrieval quality on a 20-question evaluation

`Python` `pgvector` `OpenAI API` `MCP`

### [Ghostly Echoes](https://github.com/RimaNafougui/Ghostly-Echoes) · [Play](https://rimanafougui.github.io/Ghostly-Echoes/)

Browser game where each failed run becomes a replay that helps you clear the stage. **Top 3 at an AWS workshop with 50 participants.**

- Built spec-first with the Kiro AI coding tool, checking AI-generated code task by task with tests
- Deterministic simulation that replays runs exactly from their recorded inputs

`JavaScript` `Node.js`

**Also:** [ExpenseFlow](https://github.com/RimaNafougui/expenseflow), a personal finance REST API in Java 21 and Spring Boot 3 · [MealMatch](https://github.com/RimaNafougui/MealMatch), a four-person team project where I was Scrum Master

## Experience

- **Director of Technology (volunteer), Careforall.org** · Mar. to Aug. 2026. Built the member portal, replaced a legacy WordPress site and ran the production infrastructure.
- **Software Developer (contract), Diligence Wealth Management, Manulife Wealth** · Mar. to May 2026. Cut weekly data entry from about 10 hours to 15 minutes with Python pipelines.
- **Programming Tutor, Ahuntsic College** · May 2025 to May 2026. Taught algorithms and object-oriented programming to 15+ students.

## Skills

- **Languages:** Java, Python, JavaScript/TypeScript, SQL, C++
- **Web and backend:** React, Next.js, Node.js, Spring Boot, REST APIs
- **Data and cloud:** PostgreSQL, Redis, AWS (Lambda, ECR), Docker, GitHub Actions
- **Testing:** GoogleTest, Vitest, JUnit 5
- **AI tools:** Claude Code, Kiro

Competed in the 2026 ICPC North America East Division Regional. I speak French, Arabic and English, and I'm learning Korean and Mandarin.
