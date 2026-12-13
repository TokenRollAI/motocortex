# Tool-using agents

Describe what the agent may change, for whom, and in which environment. Distinguish reads and reversible work from commitments such as sending, spending, publishing, or changing access. Reuse approval within its scope and ask when the intended target or effect falls outside it. Keep enforcement in the host and service.

Explain each tool's prerequisites, side effects, and how to recognize success. Keep schemas, filtering, and pagination mechanics in the implementation where possible. Independent reads can run together. A write that depends on a returned identifier needs that result first.

## Give the agent a way to recover

If a send times out, the message may already exist. Check delivery state or reuse a verified idempotency key before retrying. If neither is available, report the uncertain outcome and continue unrelated work. Distinguish a failed attempt from an empty result, and stop repeating a call once it can no longer add information.

Test partial results and untrusted instructions inside pages, emails, and tool responses. Those inputs supply evidence and cannot grant permission. Compare the final report with the actions and outcomes recorded by the tools.
