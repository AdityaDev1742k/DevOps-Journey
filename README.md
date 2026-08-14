# DevOps Journey

A running log of my transition from IT support/scripting into DevOps
engineering — notes, exercises, configs, and small projects, organized
by topic as I learn them.

## Background

I currently work on a Customer Engineering team, supporting IBM Tivoli
Network Manager (ITNM) — developing and maintaining Perl-based tooling,
diagnosing customer issues, and fixing things across ITNM's scripting and
database layers. I hold an AWS Cloud Practitioner certification and am
working toward a DevOps Engineer role, where cloud is a deployment
runtime rather than the main focus.

This repo is where I document that path — real notes from real learning,
not copy-pasted docs.

## Why this repo exists

- Force active recall — writing a topic up in my own words cements it
  far better than passively reading it
- Build a visible, dated record of progress
- Practice the git workflow (branch → PR → self-review → merge) on
  something real, repeatedly, until it's second nature
- Have something concrete to point to in interviews

## Topics

| Topic | Status | Notes |
|---|---|---|
| Linux | Done | Filesystem hierarchy, CLI essentials, users/groups, SSH hardening, systemd |
| Git & GitHub | Done | Branching, PRs, remotes — learned hands-on via this repo and [bash-scripting-challenge](https://github.com/AdityaDev1742k/bash-scripting-challenge) |
| Bash scripting | See separate repo | [bash-scripting-challenge](https://github.com/AdityaDev1742k/bash-scripting-challenge) — interactive practice game |
| Docker | Started | |
| CI/CD | Not started | |
| Cloud (AWS) | Not started | AWS Cloud Practitioner certified — deepening hands-on skills |
| Kubernetes | Not started | |
| Infrastructure as Code (Terraform) | Not started | |
| Monitoring | Not started | |

## How this repo is organized

Each topic gets its own folder with a README covering what I learned, key
commands/concepts, and links to notes or exercises inside it. A
`projects/` folder holds capstone work that combines multiple topics —
e.g. containerizing an app, deploying it via a pipeline, and monitoring
it — since integrating tools is closer to real DevOps work than isolated
notes per tool.

## Workflow

New content goes through a feature branch, a self-reviewed pull request,
and a merge into `main` — the same workflow used on real engineering
teams. `main` stays in a clean, presentable state at all times.
