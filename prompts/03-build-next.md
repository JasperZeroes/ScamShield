# Repeatable build instruction
Read root/scoped AGENTS, current docs/STATUS, DECISIONS, EXECUTION_PLAN and
FEATURE_TRACKER. Choose the next earliest dependency-ready P0 feature slice.
Use scamshield-feature-build and evidence-safety when relevant. Describe
planned IDs, tests and contract/migration changes; implement, execute tests,
fix defects, update actual evidence, then review with release-review skill.
Continue locally through passed gates within authorised scope; stop on truly
blocked dependency or material owner approval, not ordinary engineering
decisions. Do not build deferred features, fake providers or spend/deploy/push
without explicit authorisation. Report next steps and remaining blockers.
