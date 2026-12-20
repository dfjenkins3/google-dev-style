# Technical work descriptions

Help a reader understand the problem, the change or proposal, and its significance without requiring the original conversation. Choose the detail needed by the actual audience; do not impose a fixed template on a short update.

## PRs and change descriptions

Lead with the concrete behavior that changes and the problem it addresses. A trigger and before/after example often explain more than a list of files edited. Add the implementation decision or tradeoff a reviewer needs, followed by validation and material limitations.

Keep completed changes, proposals, and expected outcomes distinct. Describe the final diff rather than abandoned approaches. A validation claim needs an actual result: a passing unit test does not establish production performance or complete coverage.

Example, given a diff and test results that support it:

> Expired sessions now return HTTP 401. Previously, they reached the account handler and returned HTTP 500. The authentication middleware rejects them before the handler runs. Tests cover valid and expired sessions; the change has not been deployed.

Include deployment status only when relevant and known. Do not automatically add a list of things that did not change.

## Design explanations

State the goal and constraints, then explain the proposed behavior and the decisions that make it work. Identify component responsibilities, important data flow, and failure handling when relevant. Connect a decision to its consequence rather than scattering implementation facts across the document.

Compare alternatives when they help evaluate a real tradeoff. Separate assumptions from evidence and unresolved decisions from accepted ones. Use a small table or diagram when it makes relationships clearer; do not add one merely to fill a design template.

## Release notes and summaries of work

For release notes, lead with the reader-visible change and any required migration action. Anchor changes to a release or date where available. Distinguish features, fixes, and breaking changes only when that structure helps scanning.

For project or portfolio descriptions, connect the problem to the author's contribution and the supported result. Preserve the supplied first-person or team voice. Do not inflate ownership, invent impact, or turn expected benefits into measured outcomes.

For example, if only the implementation is established:

> I added retry handling for temporary upload failures.

Do not expand that into an uptime or revenue claim without evidence. When measurements are available, keep their units, baseline, scope, and measurement context. Prefer "The benchmark completed in 240 ms, down from 310 ms" to "Dramatically improved performance," provided both numbers describe comparable runs.

Define specialized terms for a broader audience while keeping the mechanism precise. A nontechnical reader may need the purpose before the component name; a reviewer may need the exact component to assess the change.
