# Agent Skills — central reference

Canonical replication guide for ERNU repositories. Install into `.agents/skills/` on a feature branch, adapt project-specific instructions, preserve upstream licenses and references, review via PR and CI before integration.

| Skill | Upstream pinned source | Purpose |
|---|---|---|
| Graphify | [Graphify](https://github.com/safishamsi/graphify/tree/1ecd1cd3829bd02332ef0f11e3ea66ded9602560) (upstream URL to verify) | Architecture and dependency graph |
| Ponytail | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail/tree/c01848810e995f356b91dfcf5d1d24fa8c5dda67) | Smallest complete implementation |
| Ponytail Review | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail/tree/c01848810e995f356b91dfcf5d1d24fa8c5dda67) | Correctness, security, performance, tests |
| Unslop | [boudra/unslop](https://github.com/boudra/unslop/tree/662ece848dcadf94c4dd0b7d59bbab4ad1fb3950) | Behavior-preserving code cleanup |

## Existing implementation reference

[MIQM staging skills](https://github.com/anatolie-ernu/Moldova-Internet-Quality-Monitor-MIQM-/tree/staging/.agents/skills) contains project-adapted instructions. Copy complete skill directories including licenses and references, not only SKILL.md. Graphify also requires its project wrapper and exclusions; adapt those to the target project. Do not index secrets or enable cloud/telemetry. Verify pinned upstream sources before installing dependencies.

## Replication

1. Read target AGENTS.md and branch policy. Create a feature branch.
2. Copy the four complete skill directories from a reviewed, pinned MIQM commit or verified upstream revision. Remove MIQM-specific assumptions and adapt paths. Preserve licenses.
3. Document the workflow in target AGENTS.md: Graphify (when available), Ponytail full, Unslop, Ponytail Review, native tests and CI.
4. Verify references, runtime prerequisites and graph exclusions. Report unavailable checks; do not claim installation succeeded without evidence.
5. Open PR; integrate only according to target branch policy. Production requires explicit approval.

This is a documentation baseline, not an executable installer or a vendored distribution. No automatic replication is performed.
