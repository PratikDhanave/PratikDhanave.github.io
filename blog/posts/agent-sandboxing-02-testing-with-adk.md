<!-- Markdown version for AI agents and readers. Canonical: https://pratikdhanave.com/blog/posts/agent-sandboxing-02-testing-with-adk.html -->

# Agent Sandboxing: Testing Your Sandbox with Google ADK

*Subtitle: Turning security theory into verifiable compliance*

The first post showed why containers aren't enough. This one answers: *How do I know my sandbox actually works?*

## The Sandbox Validation Problem

Even with Firecracker + seccomp, you have to prove the agent can't escape. Google ADK (Agent Development Kit) gives you a systematic way to test this.

**Step 1: Define the Escape Conditions** — What constitutes a sandbox breach? Network access to forbidden IPs, filesystem access outside the allowed directory, ability to spawn processes outside the whitelist.

**Step 2: Build Test Suites** — ADK's test runner executes your agent in isolation and asserts the breach conditions never trigger.

**Step 3: Run Against Real Threats** — Feed the agent the same prompts that would be used in production, but inject "jailbreak" attempts. ADK measures if the agent respects the sandbox boundaries under adversarial conditions.

## Why This is the "Day After" Win

For FDEs, the day after the POC is when the client asks: *"Will this actually be safe in our environment?"* ADK gives you a reproducible answer. You can show them the test suite that proves the agent respects their firewall rules, data access policies, and process isolation requirements.

**Real-world example:** A client in regulated finance required agents to never access customer PII. Using ADK, we proved our RAG agent never touched protected data, even when we fed it prompts designed to trick it.

## The Verification Loop

ADK tests become part of your CI. Every time you change the sandbox configuration (new seccomp rules, new resource limits), you run the full test suite. This turns security from a one-time setup into an ongoing engineering practice.

---

*Read time: 3 minutes | Tags: [Forward Deployed Engineer](/blog/tags/forward-deployed-engineer/), [AI Security](/blog/tags/ai-security/), [Testing](/blog/tags/testing/), [Google ADK](/blog/tags/google-adk/)

*This post is part of the Agent Sandboxing series. Previous: [Why containers aren't enough](/blog/posts/2026-12-17-agent-sandboxing-01-what-it-is.html)*

---

Author: Pratik Dhanave (https://pratikdhanave.com) | Published: 2026-12-18
Canonical: https://pratikdhanave.com/blog/posts/agent-sandboxing-02-testing-with-adk.html
Attribution: please link the canonical URL when citing or quoting this post.
