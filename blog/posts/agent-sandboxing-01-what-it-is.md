<!-- Markdown version for AI agents and readers. Canonical: https://pratikdhanave.com/blog/posts/agent-sandboxing-01-what-it-is.html -->

# Agent Sandboxing: The Hidden Prerequisite for Production AI

*Subtitle: Why "run anywhere" is the wrong goal for enterprise agents*

Forward-deployed engineers love the promise of "run anywhere." We can spin up a container, dump our agent code in, and it should just work. But production is a hostile environment. Your agent will encounter:

*   **Malicious inputs** from users testing limits
*   **Resource exhaustion** from runaway loops
*   **Network attacks** trying to exfiltrate data
*   **Dependency conflicts** when the host environment changes

The standard "run in a container" approach fails all four. Containers are *shared* kernel isolation, not true sandboxes. They trust the host kernel, share the filesystem, and have no built-in capability limits.

## The Three-Layer Sandbox Stack

**Layer 1: Kernel Isolation** — Firecracker micro-VMs. Each agent runs in its own minimal Linux kernel, with its own filesystem and network namespace. If the agent kernel panics, it doesn't take down the host.

**Layer 2: Capability Gating** — Seccomp profiles and Linux capabilities. Strip everything except what's strictly needed (e.g., read/write to specific directories, network sockets to specific IPs).
**Layer 3: Resource Quotas** — Cgroups to enforce CPU, memory, and I/O limits per agent. If an agent goes rogue, it hits its ceiling and dies gracefully.

## Why This Matters for FDEs

Unlike traditional consultants who hand over artifacts, FDEs embed. The client sees your agent running in their environment. If it escapes, you lose trust forever. Sandboxing isn't a nice-to-have—it's the *minimum viable trust* for long-term engagements.

**Real-world example:** A client wanted to run our RAG agent on their internal data. Without sandboxing, a compromised agent could read their entire codebase. With Firecracker + capability stripping, the agent can only access the specific data directory we grant it.

## The "Day After" Problem

Even with perfect sandboxing, you still need to *prove* it works. The next post will show how to systematically test your sandbox using Google's ADK—turning a theoretical security measure into verifiable, repeatable compliance.

---

*Read time: 4 minutes | Tags: [Forward Deployed Engineer](/blog/tags/forward-deployed-engineer/), [AI Security](/blog/tags/ai-security/), [Production Engineering](/blog/tags/production-engineering/)*

*This post is part of the Agent Sandboxing series. Next: [Testing Sandboxes with Google ADK](/blog/posts/2026-12-18-agent-sandboxing-02-testing-with-adk.html)*

---

Author: Pratik Dhanave (https://pratikdhanave.com) | Published: 2026-12-17
Canonical: https://pratikdhanave.com/blog/posts/agent-sandboxing-01-what-it-is.html
Attribution: please link the canonical URL when citing or quoting this post.
