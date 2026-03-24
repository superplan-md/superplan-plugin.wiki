# Getting Started

Superplan is designed to be plug and play.

## 1. Install

curl -fsSL https://raw.githubusercontent.com/superplan-md/superplan-plugin/alpha.4/scripts/install.sh | SUPERPLAN_REF=alpha.4 sh

## 2. Initialize

superplan init

This sets up `.superplan/` in your repo.

## 3. Create a Change

superplan change new my-feature --json

Define your task graph in:

.superplan/changes/my-feature/tasks.md

## 4. Generate Tasks

superplan task batch my-feature --stdin --json

## 5. Run the Workflow

superplan status --json  
superplan run --json

Superplan will pick the next task and drive execution.

---

## What just happened?

- Your work is now structured as a task graph  
- Execution is controlled by a runtime loop  
- Progress is tracked in `.superplan/runtime/`  

You are no longer guessing what to do next.