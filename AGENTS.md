# Working on ANIMA

- Read README.md, PROJECT_VISION.md, ARCHITECTURE.md, ROADMAP.md and DECISIONS.md before changing the project. Respect the current task scope. Planning proposals and roadmap candidates are provisional.
- Explain work to the owner in Spanish. Keep technical documents in English. Teach the relevant Python, bpy, Git or design concept through the change and explain how to verify it.
- English is the primary language for public documentation. Review the Spanish translation after every significant public documentation change and update it as needed. Keep README.md and README.es.md aligned in content, structure and language links. Create docs/en/ and docs/es/ only when there are real installation or usage guides to publish.
- Work in small, reviewable increments. Keep the project working. Avoid speculative infrastructure, external dependencies and host-specific code beyond Blender unless explicitly agreed.
- For each tool, document a real problem, compare native and existing alternatives, identify measurable value and agree on requirements and edge cases. Then implement the smallest useful behavior, test in Blender 5.2, review the code with the owner and record lessons before considering release.
- Keep rules independent of bpy and tools independent of each other's internals. Follow the safety and test guidance in ARCHITECTURE.md. Keep QA read-only.
- Run relevant tests and report what passed, failed or remains unverified. Distinguish Python checks from actual Blender runs.
- Update affected documents when decisions change. Record alternatives and tradeoffs in DECISIONS.md. Never commit, push or publish without explicit authorization.
