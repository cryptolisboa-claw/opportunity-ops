# Repository Blueprint

## Mission

Create an operating system for opportunity generation and conversion across consulting, fractional, strategic contract, and selective employment lanes.

## What this repo is

A decision and execution system for:
- deciding which opportunities deserve attention
- tailoring narrative by lane
- organizing proof assets
- tracking live opportunities
- improving conversion over time

## What this repo is not

- a replacement for the CV site repo
- a generic CRM clone
- a mass application engine
- a portfolio website

## System layers

1. strategy layer
- target markets
- lane definitions
- positioning
- offer packaging
- qualification rules

2. asset layer
- CV variants
- case studies
- outreach templates
- recruiter response scripts
- proposal building blocks
- interview stories

3. pipeline layer
- opportunity tracker
- source tracking
- stage movement
- notes and next actions
- response analytics

4. execution layer
- opportunity evaluation workflow
- outreach workflow
- application workflow
- follow-up workflow
- review loop

5. automation layer
- optional scanning
- templated generation
- enrichment
- reminders and integrity checks

## Relationship to other repos

- CV repo: presentation and candidate asset delivery
- opportunity-ops repo: strategy, tracking, workflow, asset planning, conversion system

## Source-of-truth principle

Each major concern should have one canonical source.
Avoid duplicating the same narrative across multiple files without a clear generation path.

## Zero-to-hero requirement

The system must be useful before advanced automation exists.
That means manual-first workflows should be designed before scanners, dashboards, or batch processors.
