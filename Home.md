# =========================
# Home.md
# =========================
# Superplan Wiki

Superplan is a CLI that turns planning into controlled execution.

This wiki explains how Superplan structures work, tracks runtime state, and enables deterministic workflows for humans and AI agents.

## Start Here

- [Getting Started](Getting-Started)
- [Core Concepts](Core-Concepts)
- [Workflow](Workflow)

## Deep Dive

- [Task Model](Task-Model)
- [Runtime](Runtime)
- [Commands](Commands)
- [Skills](Skills)

## Help

- [FAQ](FAQ)


# =========================
# Getting-Started.md
# =========================
# Getting Started

## Install

curl -fsSL https://raw.githubusercontent.com/superplan-md/superplan-plugin/alpha.4/scripts/install.sh | SUPERPLAN_REF=alpha.4 sh

## Initialize

superplan init

## Create a Change

superplan change new my-feature --json

## Run Workflow

superplan status --json
superplan run --json

Superplan will guide execution step by step.


# =========================
# Core-Concepts.md
# =========================
# Core Concepts

## Change
A unit of work tracked under `.superplan/changes/`.

## Task Graph
A structured breakdown of work into executable tasks.

## Task Contract
Each task defines:
- description
- acceptance criteria
- dependencies

## Runtime State
Stored under `.superplan/runtime/`:
- progress
- status
- execution history

## Execution Loop
Superplan determines and runs the next valid task.


# =========================
# Workflow.md
# =========================
# Workflow

Superplan follows a deterministic execution loop:

1. Define a change
2. Shape tasks
3. Execute tasks
4. Review and approve

## Loop

superplan status --json
superplan run --json

## Lifecycle

- in_progress
- in_review
- done
- blocked

Superplan ensures tasks move through this lifecycle correctly.


# =========================
# Commands.md
# =========================
# Commands

## Core

- superplan init
- superplan change new
- superplan task new
- superplan task batch

## Execution

- superplan status
- superplan run

## Task Lifecycle

- superplan task complete
- superplan task approve
- superplan task block
- superplan task fix

## Maintenance

- superplan sync
- superplan doctor
- superplan update


# =========================
# Task-Model.md
# =========================
# Task Model

Tasks are defined in markdown files under:

.superplan/changes/<slug>/tasks/

## Required Fields

- task_id
- status
- priority

## Sections

- Description
- Acceptance Criteria

## Dependencies

- depends_on_all
- depends_on_any

Tasks form a directed graph executed by Superplan.


# =========================
# Runtime.md
# =========================
# Runtime

Runtime state is stored under:

.superplan/runtime/

## Files

- tasks.json → task state
- events.ndjson → execution log
- session.json → current run

## Purpose

- track execution
- ensure consistency
- enable resumability

Superplan uses runtime state to determine the next task.


# =========================
# Skills.md
# =========================
# Skills

Skills guide how agents interact with Superplan.

## Categories

- Entry → routing and engagement
- Planning → shaping work
- Execution → running tasks
- Review → validation
- Debug → troubleshooting

Skills enforce structure and prevent drift.


# =========================
# FAQ.md
# =========================
# FAQ

## Why use a CLI?
Because execution requires deterministic state, not chat memory.

## Is this only for AI agents?
No. Humans can use it directly.

## Where is data stored?
Inside the repo under `.superplan/`.

## Can work be resumed?
Yes. Runtime state enables resumability.

## Do I need all commands?
No. Most workflows use:
- status
- run