# Judgement

Shared engineering decisions for [HELM](https://github.com/earlAchromatic/helm), [SAGE](https://github.com/earlAchromatic/sage) and other tools. Start with [principles](principles.md). Read [frontend](frontend.md) only for interface work. This is a Markdown library with no activation trigger.

## Install once per environment

For standalone Codex or a shared developer home, run

```sh
git clone https://github.com/earlAchromatic/judgement.git "$HOME/.agents/judgement"
```

For a Blackbird v2 backend with a persistent OpenHands home, run inside the node as the agent user

```sh
git clone https://github.com/earlAchromatic/judgement.git "$HOME/.openhands/judgement"
```

Choose one. Both roles look for the directory under `~/.agents` first, then under `~/.openhands` only if the first is absent. Use a single checkout for all pages. Install each complete role separately in its normal skill directory. Standalone Codex can use `~/.agents/skills/helm` and `~/.agents/skills/sage`. Reviewable operations still require the role's own MCP connection.

Update the chosen checkout with `git -C <checkout> pull --ff-only` between tasks. Start a fresh task for new guidance. No runtime network access or role rebuild is needed.

## Improve one thing at a time

Keep the two entry filenames stable. Link new detail from the relevant page. Prefer a concrete tradeoff and a counterexample to another blanket rule. Keep product contracts in project documentation and role behavior in the consuming skill. Use public, product-neutral examples.

For an optimizer, use an isolated home with the candidate role and a fixed library revision, or hold both roles fixed and vary this checkout. Run the [paired cases](evals/cases.md) for both roles before promoting a shared change. Keep expected outcomes outside model inputs.
