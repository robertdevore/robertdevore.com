---
title: "52 Releases Later: Lessons From a Node.js Security Update"
description: "The latest Node.js security updates sent me through 63 repositories across Kujo and my related projects."
custom_url: "52-releases-later-lessons-from-a-node-js-security-update"
author: "Robert DeVore"
date: "2026-10-23"
canonical: "https://robertdevore.com/52-releases-later-lessons-from-a-node-js-security-update/"
template: "signal-a"
nav_hide: true
excerpt: "The latest Node.js security updates sent me through 63 repositories across Kujo and my related projects."
categories: ["Developer Tools"]
tags: ["Engineering"]
featured_image: "/assets/images/writing/52-releases-later-lessons-from-a-node-js-security-update/cover.jpg"
---

![A production line carrying rows of components.](/assets/images/writing/52-releases-later-lessons-from-a-node-js-security-update/cover.jpg)

The latest Node.js security updates sent me through 63 repositories across [Kujo](https://github.com/kujolang/kujo) and my related projects.

From the first published release to the last: **30 hours, 14 minutes**.

That window produced 52 releases: 49 stable releases and three prereleases. Eight other projects received updates without a new release. Three releases remained deferred.

The research, inventory, and initial upgrade work started before that clock. Those 30 hours measure the release window, not the entire effort.

It was a substantial maintenance job, and it showed me exactly where my setup needs to improve.

## Start by finding what actually uses Node

The October 21 Node.js security release addressed DNS and TLS validation flaws, permission bypasses, and a Brotli decoder vulnerability that could allow remote code execution under affected conditions. Patched releases were available for Node 22, 24, and 26. [Node.js security advisory](https://nodejs.org/en/blog/vulnerability/october-2026-security-releases)

My first step was to inventory every related repository and identify where Node was involved.

That included applications, command-line tools, browser tests, build scripts, adapters, and release workflows. A project could have a native runtime and still depend on Node to build, test, or package part of it.

I also had to remove aliases and duplicate worktrees from the inventory. Counting directories would have overstated the number of projects and made it easier to miss unfinished work.

Each repository needed a clear record: what it used, what changed, what had been tested, and what remained.

## Work through the releases in batches

I worked with Codex to move through that inventory in batches.

We updated runtime requirements and affected dependencies, ran the applicable checks, investigated failures, and fixed what prevented each project from shipping.

The checks varied by project. Some needed browser testing. Others needed native compatibility checks, API tests, recovery exercises, or installation tests.

This is where the work grew beyond version changes.

We encountered outdated fixtures, runtime compatibility problems, dependency vulnerabilities, and packaging errors. RAG’s follow-up security testing also found a redaction denial-of-service bug that needed a fix and regression coverage.

The resulting releases included [Kujo 1.9.0](https://github.com/kujolang/kujo/releases/tag/v1.9.0), [Workcell 1.3.0](https://github.com/kujolang/workcell/releases/tag/v1.3.0), [MCP 1.3.3](https://github.com/kujolang/mcp/releases/tag/v1.3.3), [RAG 1.1.0](https://github.com/kujolang/rag/releases/tag/v1.1.0), and updates across the [CMS](https://github.com/kujolang/cms/), developer tools, integrations, and websites.

Some included other completed improvements alongside the security work. Each release needed an accurate description of its full scope.

## Verify what people will download

A passing test suite in a working directory is only part of a release.

Published archives can have missing files, incorrect metadata, or contents that differ from the tested source. We downloaded release assets, checked manifests and checksums, and tested fresh installations where applicable.

Then we checked the documentation, registries, and live sites that pointed people toward those releases.

That final stretch takes time. It is also where “the code is fixed” becomes “the update is available and has been checked.”

## What the process taught me

**Updating dependencies and updating Node are separate jobs.** A clean npm audit doesn't establish that the process is running on a patched Node version.

**Test evidence needs a revision and an environment.** "Passed" is useful when I can identify the commit, runtime, platform, and checks behind it. Shared dependencies and concurrent changes can make earlier results stale.

**Local verification and hosted CI need separate status.** Some local tests encountered timing failures while CI passed. Some hosted jobs couldn't start because of billing restrictions or runner availability. Those need different explanations.

**Release readiness has boundaries.** Workcell Studio remained a prerelease because production-host qualification was separate work. [RAG](https://github.com/kujolang/rag/) needed a clear decision about its supported local scope. Passing update checks didn't automatically settle either question.

**Deferring a release can be the correct result.** Three releases remained deferred. Keeping gaps visible was part of finishing the review without bullshitting myself (or you).

**Agent throughput depends on the whole setup.** Builds, browser sessions, tests, and agents compete for resources. More concurrent work helps only while the machine can support it and the results remain easy to reconcile.

## What I want to improve next

This work gave me a clear direction for upgrading my setup.

I'm updating my inventory of repositories, runtime requirements, shared dependencies, release commands, and deployment targets. The next advisory should begin with an exposure list I can quickly verify.

I want more consistent release automation, with evidence at each stage: tested commit, test results, package contents, published checksums, and deployment checks.

I want better scheduling for heavy builds and browser suites, with dedicated runner capacity where it makes sense. My daily dev work and a large release campaign shouldn't have to compete for every available resource.

Each agent is currently able to pick up a compact record of what passed, what failed, and what remains, without repeating completed work or reconstructing hours of history. It uses Strata for memory, and I want to continue to make it's usability better.

The goal is to reduce coordination and repetition while keeping the verification that matters.

Shipping 52 releases in just over 30 hours was a substantial effort, I'm not gonna lie 😂

I'm just happy that now I know how to make the next security response faster, easier to review, and less dependent on me keeping the whole process in my head.

Which, if you know me, is a dangerous place to be 🙃

[Originally published on X](https://x.com/deviorobert/status/2113702513681564031)

## Related Reading

- [Accountability for Agentic Workflows, and the Kujo tooling that makes it possible](/accountability-for-agentic-workflows/)
- [7 New Kujo Helpers for Safer AI-Assisted Development](/7-new-kujo-helpers-for-safer-ai-assisted-development/)
- [Jidoka and the Future of Autonomous Software Factories](/jidoka-and-the-future-of-autonomous-software-factories/)
