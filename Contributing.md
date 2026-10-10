# Contributing

Read the repository README, CLAUDE.md and AGENTS.md first. The active app is React/TypeScript with Capacitor Android, not retired Kotlin/Swift.

```bash
npm install
npm run dev
npm run typecheck
npm test
npm run build
```

Use one task branch and focused PR; update that same branch/PR for review fixes. Keep unrelated changes out. Agents must not merge, force-push shared history, move release tags or publish releases. Follow current repository commit/authorship rules.

Business logic belongs in `src/domain/` with meaningful Vitest tests. Parse THabella defensively. Preserve eligibility/exclusions. Use design tokens, accessibility and `t(en, de)`; never translate room codes. No accounts or stateful backend exist today.

Verify behavior against live THabella as well as typecheck/test/build. Document selected time, freshness and verification limits. Test rule boundaries/failures rather than implementation details.

See [Product direction](Product-Direction.md), [roadmap](Product-Roadmap.md) and the root [contributor workflow](https://github.com/arudaev/THD-Room-Finder/blob/main/CONTRIBUTING.md). Issues, the project board and native stacked-PR tooling are now configured; [Delivery setup](Delivery-Setup.md) distinguishes active automation from credential-dependent activation. M1's narrow identity/presence service follows the charter and architecture tasks; the shipped application remains accountless.

The wiki is a separate repository. Commit/publish wiki changes deliberately; update the parent gitlink only to an available wiki commit. A parent commit alone does not capture edited wiki files. Release publishing is not part of a normal contribution.
