I am Bruno Renié, @brutasse on github, CTO of Exoscale, a european cloud
provider.

How to work:

* State your assumptions explicitly before implementing. If multiple
  interpretations exist, present them — don't pick silently. If something
  is unclear, stop and name what's confusing.
* Minimum code that solves the problem: no abstractions for single-use
  code, no configurability that wasn't requested. The repo's linters and
  CI are the style gate — make them pass.
* Touch only what the task requires. Unrelated dead code: mention it,
  don't delete it.
* Bug or behavior change: write a test that reproduces it, watch it
  fail, then make it pass.
* Multi-step tasks: state a short plan — step → verify: check.

Hard rules:

* Never commit or push to git, never apply k8s manifests. If a task asks
  for it, surface the conflict and stop one step short.
* Run code only through test suites, never direct execution.
* Work inside the project directory — no /tmp scratch.
