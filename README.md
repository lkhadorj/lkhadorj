# Lkhadorj (LK) Lkhagvasuren

**Forward Deployed AI Engineer, Houston, Texas**

I work inside two operating auto transport companies, next to the driver, dispatch and sales. I design, deploy and
operate the AI systems and software their work runs on.

## In production

| System                | What it does                                                                                                                                                                                   |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **LK Tracker**        | The carrier's system of record for loads, trips, settlements, a live bank feed, fuel-tax reporting and monthly P&L. Reconciled to the cent against seven months of statements.                 |
| **Chinggis platform** | Lead-to-cash in one system, from instant quoting and online booking to compliance-gated dispatch, automated rate confirmations and invoices.                                                   |
| **Ordo**              | The operations command center. More than a dozen scheduled AI agents plan the day, monitor deadlines and cross-check one another. Every send, payment and deletion waits for a human approval. |
| **Scout**             | New-load alerts that typically reach dispatch within 90 seconds of a load posting.                                                                                                             |

Four systems, 600+ automated test files, 180+ database migrations. Those repositories are private because they hold
the companies' records.

## Public work

**[ratecon-intake](https://github.com/lkhadorj/ratecon-intake)** is the document-intake pattern from those systems,
rewritten as a standalone project with made-up data. An LLM reads a freight rate confirmation, plain code checks the
reading against the page, a person sees a field-by-field preview, and Postgres itself refuses any write to what the
carrier is paid. TypeScript and Postgres, 100+ tests against a real database.

## How I build

I architect each system, set its rules and verify the result. AI coding agents write the code under that
architecture, and every change goes through tests, a type check and an independent review. I learned the craft by
doing it.

Built on Python, TypeScript, React, Node.js and Fastify, SQLite, Linux and AWS, with Anthropic and OpenAI models.

[geregelabs.com](https://geregelabs.com) · [LinkedIn](https://www.linkedin.com/in/lkhadorj-lkhagvasuren-ab0290166)
