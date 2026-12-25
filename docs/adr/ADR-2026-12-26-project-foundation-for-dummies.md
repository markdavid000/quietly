# Setting up the Quietly project, in plain English

- **Status:** Proposed
- **Technical version:** [ADR-2026-12-26-project-foundation.md](ADR-2026-12-26-project-foundation.md)

## What is the problem?

Quietly lets a group split a cost by what each person can afford, without anyone knowing who paid less. Before building it, we need a project that is set up properly from day one, so we can move fast without causing bugs.

## What are we doing about it?

We copy the setup we already use for TintSwap and Busted: the same folders, the same automatic checks, and the same rule that every change goes through a review step before it reaches the live site.

## What changes for people?

The team can start on Quietly's screens straight away. Every change is checked automatically before it can be merged, and nobody, including the owner, can push straight to the live site. Commits are always credited to the right GitHub account.

## What could go wrong?

Quietly needs TintSwap's test tokens, so it cannot be fully tried out until TintSwap is live. The checks also add a few minutes to each change; we keep decision records short rather than skip them.
