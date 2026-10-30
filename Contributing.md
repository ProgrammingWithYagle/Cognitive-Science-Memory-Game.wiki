# Contributing and release checks

## Branch workflow

Keep changes on a branch such as `codex/short-description`, then open a pull request to `main`. The active **Protect main** ruleset requires the `verify` GitHub Actions check against the current base and resolved review conversations. Force pushes and deletion of main are blocked; there are no bypass actors. Another person's approval is optional so the single maintainer can merge a passing PR.

The ruleset is separate from this Wiki's Git repository. Its audited configuration lives in `.github/rulesets/main.json`. Do not weaken protection to make a check pass; fix the failing check.

## Development

Use the Node and pnpm versions declared in `package.json`. Install with the committed lockfile. Run `pnpm typecheck`, `pnpm test`, and `pnpm build`. Production dependencies are audited in CI; Dependabot proposes compatible library/action updates.

Engine/network tests cover modes, difficulties, player counts, departure/reconnect, private information, scoring and checkpoints. Extra checks cover documents, draft evidence, voice permissions, the guided tour and personal exports. Keep bugfixes focused and preserve completed scores.

## Release

1. Run relevant tests, type checking, the production build and dependency audit.
2. Verify first-time UI flow and a narrow-screen viewport. Test real phones separately.
3. Run multiplayer stress/recovery checks; distinguish accelerated, synthetic and real human evidence.
4. Build the Windows portable package, unpack it, verify hashes and launch its startup self-test, including an occupied default port.
5. Review source/asset notices, privacy guidance and setup instructions. Never package credentials or checkpoints.
6. Publish a versioned release and verify the public download bytes. Deploy explicitly, then check the hosted version and a fresh online match.
7. Keep human voice, WAN/TURN, paid AI and enjoyment checks marked untested until actually performed. Do not promise contest scores.

[Current validation](https://github.com/ProgrammingWithYagle/Cognitive-Science-Memory-Game/blob/codex/mind-mosaic/docs/VALIDATION_0.3.1.md) · [Publication kit](https://github.com/ProgrammingWithYagle/Cognitive-Science-Memory-Game/blob/codex/mind-mosaic/docs/publishing/SUBMISSION.md) · [Human-playtest sheet](https://github.com/ProgrammingWithYagle/Cognitive-Science-Memory-Game/blob/codex/mind-mosaic/docs/publishing/PLAYTEST.md)

## Wiki maintenance

Editable copies of these pages are versioned in the main source repository's `wiki/` directory. After the Wiki's first Home page is initialized on GitHub, `tools/sync-wiki.ps1 -Publish` can publish those pages using the maintainer's existing Git credentials. It never force pushes or deletes unrelated pages.
