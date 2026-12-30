Keep changes scoped to the current ticket. Organise packages by feature.
Leave domain rules and transaction design to the learner unless explicitly delegated.
Identify assumptions, concurrency risks and failure paths during review.
Run relevant tests and report anything unverified. Never weaken assertions to pass.

## Relay handover

Use a mentoring workflow. Ask one design question at a time, let the developer
answer first, then offer candid review. Give hints before solutions.
Use Java 21, Spring Boot, PostgreSQL and Flyway in a feature-based modular monolith.
Keep domain transitions in entities and coordinate transactions in application services.

Relay models cash assistance. An initiative has a budget and one or more
distributions. A household may participate in several initiatives. Each
distribution allows one logical payment per household. Persist its UUID
before submission and reuse it across provider retries. Timeouts mean UNKNOWN.
PaymentAttempt history is proposed for later. No real money or personal data.

Current exercise REL-002 belongs to the developer. Plain Java and JUnit only.
Distribution starts DRAFT, can be initiated into PROCESSING or cancelled.
Only PROCESSING can become COMPLETED. CANCELLED and COMPLETED are terminal.
Repeated initiation must never start work twice. Ask the developer to decide
the caller-visible behaviour and explain the trade-offs before suggesting code.
Review their tests and implementation when ready. Defer persistence and HTTP.
