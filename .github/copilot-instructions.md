# Checking a register history

- Keep `src/checker.ts` usable by the browser and the CLI. This project runs TypeScript directly with Node.js 24.3+ and builds browser modules with `stripTypeScriptTypes`.
- Preserve precedence when one operation ends exactly as the next starts. Distinguish zero cost, a positive minimum and no value-compatible order. Check changes against the permutation oracle in `tests/checker.test.mjs`.
- Keep `examples/incident.json` and `examples/primary.json` as recorded histories. Put synthetic variants in tests. A proposed order still needs verification by the checker.
- Run `npm test`, `npm run build` and `npm run replay`. The last command uses two local HTTP servers. Reserve `npm run cluster` for an explicit Kubernetes run. Check English and German after UI edits.
