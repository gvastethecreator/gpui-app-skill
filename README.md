# GPUI App

Agent Skill for writing, reviewing, profiling, and upgrading apps and component libraries built on [GPUI](https://github.com/zed-industries/gpui) (Zed's Rust UI framework) or a GPUI fork.

It starts by checking the locked GPUI flavor in `Cargo.toml` and `Cargo.lock` instead of guessing APIs from memory, scopes `cx.notify()` and frame requests to avoid full-tree rebuilds, and matches each claim to the right proof seam (`#[gpui::test]`, rendered capture, or optimized frame timing).

## Quick start

```text
npx skills add gvastethecreator/gpui-app-skill
```

Or copy the whole repository folder (`SKILL.md`, `references/`, and `agents/openai.yaml`) into the skill directory your agent already loads.

## What it covers

Entry point: [SKILL.md](SKILL.md).

Branch references in [references/](references/):

- [state-and-entities.md](references/state-and-entities.md): state, views, subscriptions, async tasks, keyed state, and reentrancy panics.
- [rendering-and-performance.md](references/rendering-and-performance.md): slow frames, idle CPU, `.cached()`, `deferred`, heavy drawing, and foreground stalls.
- [layout-and-elements.md](references/layout-and-elements.md): flex layout, popups and layering, `canvas` or custom `Element`, hitboxes, text, opacity, images, theme, and multiple windows.
- [lists.md](references/lists.md): large collections with `uniform_list` or `list`/`ListState`, scrolling, and drag reordering.
- [animation-and-frame-pacing.md](references/animation-and-frame-pacing.md): frame drivers, stop conditions, and reduced motion.
- [input-focus-actions.md](references/input-focus-actions.md): shortcuts, actions, key contexts, focus, mouse, hover, tooltips, and drag and drop.
- [testing-and-proof.md](references/testing-and-proof.md): `#[gpui::test]`, `test-support`, capture harnesses, render counts, and frame timing.
- [build-times.md](references/build-times.md): slow or repeated builds, build profiles, and Windows build failures.
- [flavors-and-upgrades.md](references/flavors-and-upgrades.md): identifying the GPUI source, forks and wrappers, vendored patches, and upgrades.

License: [MIT](LICENSE).
