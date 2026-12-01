# Documentation Assistant

An ASP.NET Core service that answers questions from a document set with source citations, access
checks and one controlled tool.

## Capabilities

1. **Working AI API.** ASP.NET Core API with structured output, conversation context and explicit
   error handling.
2. **Grounded answers.** Retrieve relevant documents, cite sources, enforce access checks, and
   handle missing evidence without inventing an answer.
3. **Controlled tool use.** One tool with input validation and authorization enforced in
   application code, approval before any state change, integrated through MCP.
4. **Measured quality.** Deterministic tests plus at least 10 fixed evaluation cases with expected
   outcomes, including failures. An evaluation report covering results, traces, latency and cost,
   stating explicitly where usage data is unavailable.

## Technical scope

- Model integration through Microsoft.Extensions.AI: conversation context, structured output, retries.
- Retrieval: embeddings, vector search, source citations, access checks.
- Tools: tool contracts, validation, permissions, human approval, MCP integration.
- Operations: OpenTelemetry traces, latency and cost tracking, deployment and CI/CD.

Constraints: C# / .NET on Azure. Synthetic documents only. Approved services only.

## Conventions

- Significant design decisions are recorded as short ADRs in `docs/adr/`, each comparing the
  options on quality, latency, cost and failure behaviour.
- Every change comes with tests.
- Evaluation cases are fixed and versioned. Failing cases are kept and reported, not removed.
- One logical change per commit, with a message that says what changed and why.

## Decisions

Record each one as it is made, with a link to its ADR: document domain, the tool and its
state-changing action, chat model and embedding model, vector store, access model, hosting and
CI/CD target.

Acceptance criteria: `docs/acceptance-criteria.md`.

## Commands

Add build, test and evaluation commands here when the solution exists.
