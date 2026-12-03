# nostr-game-controller

Draft Nostr message formats and a TypeScript reference implementation for publisher-owned game definitions (`game.json`: identity, launch URL, artwork, players, scoring, capabilities and a `controller.profile` section) and portable game controllers, with Swift and Kotlin reference renderers and shared fixtures. Needs: Node.js or a browser, or Swift/Kotlin renderers; a draft spec not on npm. No network needed; publishing discovery events uses Nostr relays and a Nostr key. No money. The proposals are drafts, not accepted NIPs. The package is `private` and no npm publication is claimed. It introduces no new discovery event kind; it extends an existing game submission event. High-frequency input and private pairing credentials are never published on Nostr.

## Build & Test

| Command | Purpose |
|---------|---------|
| `npm ci` | Install dependencies (CI uses Node 24) |
| `npm run build` | Bundle with `tsup` |
| `npm run typecheck` | `tsc --noEmit` |
| `npm test` | Build, then `node --test test-profile.mjs` |
| `npm run check` | Typecheck then test |

CI runs `npm ci`, `npm run typecheck` and `npm test`. There is no separate lint script.

## Structure

```
reference/src/     TypeScript reference (controller-profile, game-definition, nostr-profile, thumb-layout, browser, index)
reference/swift/   Swift reference renderer
reference/kotlin/  Kotlin reference renderer
fixtures/          Shared fixtures (protocol, controller profile, thumb layout, tilt)
examples/          Complete game definition and controller profile examples
*.schema.json      JSON Schemas for definitions and controller profiles
NIP-XX-*.md, session-v2.md   Draft specifications
test-profile.mjs   Test runner entry
```

## Conventions

- British English in prose and comments.
- TypeScript, Swift and Kotlin must agree on the same bounded profile and the same fixtures (54 viewport/control fixtures and eight geometry snapshots). Change fixtures and all three renderers together.
- Schemas, examples, fixtures and the drafts must stay consistent with each other.
- Package entry points are `.` and `./browser`; `files` lists `dist`, both schemas and `examples`.
- Rendering improvements must not change the wire contract.

## Key Files

| File | Purpose |
|------|---------|
| `NIP-XX-game-definitions.md` | Game definition draft |
| `NIP-XX-game-controllers.md` | Controller section draft |
| `session-v2.md` | Live session binding |
| `controller-profile.schema.json`, `game-definition.schema.json` | Validation schemas |
| `reference/src/game-definition.ts` | `controllerProfileFromGameDefinition`, `controllerProfileFromGameDefinitionEvent` |
| `reference/src/browser.ts` | Explicit publisher input bridge |
| `SOURCE.md` | Source notes |

## Common Pitfalls

- Do not describe the drafts as accepted standards or claim any catalogue already imports them.
- Do not publish to npm or change `private`.
- A signature does not grant wallet or signing permission. Signed discovery pins the independently trusted publisher, game id, signature, URL and score-kind tags; do not weaken that.
- Do not put high-frequency input or pairing credentials in published events.
- `nostr-tools` and the build tools are pinned exactly in `devDependencies`; keep them exact.
- Do not edit expected fixture values to make a failing renderer pass; fix the renderer.
