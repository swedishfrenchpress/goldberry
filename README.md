# Goldberry

An agent skill that runs a Bombadil-style property-based audit on native apps.

You say what must always be true of your app. The agent builds an explorer inside your own UI-test target, lets it wander the real app on a simulator or a plugged-in phone, checks every property on every step, and turns each thing it finds into a regression test and a fix. It is made for leaving running overnight.

## Credit

The idea belongs to [Bombadil](https://github.com/antithesishq/bombadil), built by the team at [Antithesis](https://antithesis.com). Bombadil is property-based testing for web and terminal UIs: you write properties and action generators, it explores your app and reports every state where a property broke. Reading how it works is what made this skill possible, and the loop at the heart of this skill (extract state, check properties, pick an action, wait, repeat) is theirs. Thank you to everyone who works on it.

Goldberry exists only because Bombadil does not drive SwiftUI or Jetpack Compose. It borrows the method and none of the code. It is an independent project, not affiliated with or endorsed by Antithesis.

**If your app is a web app or a terminal UI, use Bombadil, not this.** It is faster, it has a real specification language with temporal operators, and it can reproduce and shrink failures for you. Start with the [Bombadil manual](https://antithesishq.github.io/bombadil/).

The name: in Tolkien's stories Goldberry is Tom Bombadil's partner. She keeps the house in the same forest.

## Install

```bash
npx skills add https://github.com/swedishfrenchpress/goldberry --skill goldberry
```

Or copy `skills/goldberry` into your agent's skills folder.

## Use

Ask for it in your own words. For example:

- "Run a Bombadil-style audit on the iOS app in the simulator tonight and fix what you find."
- "My Pixel is plugged in. Fuzz the Android app for layout bugs and jank, report only, do not change app code."
- "Property-test the checkout flow at the largest text size on the smallest phone."

The agent asks up to five short questions first (what you want to wake up to, which kinds of bug, what data, what it may do to your device, where its edits should stop), then gets on with it.

## What it does

1. Agrees the run with you.
2. Reads your project for what it can reuse: test helpers, launch hooks, identifiers, and the rules written in your product and design docs.
3. Writes properties. Generic ones (no crash, no blank screen, nothing clipped, nothing overlapping, nothing stuck, Back works, frames in budget) plus your own rules turned into checks.
4. Builds a seeded, opt-in explorer in your UI-test target: a snapshot extractor, a property checker, a coverage-guided action planner, and a runner that writes a trace and screenshots.
5. Sweeps every screen across data, text size, appearance and device size, because most layout bugs need the right conditions more than the right sequence.
6. Triages each violation as a real bug, a mistake in a property, or a design decision for you.
7. Shrinks each real bug to the shortest test that fails, fixes it, and verifies.
8. Puts your device back the way it was and writes a report that starts with the state of your phone.

What you keep afterwards: the explorer, which you can run again with one command, and a set of plain regression tests that run in your normal suite.

## How well it works

On its first overnight run, against a native iOS and Android app with a real backend on a local test network, it found and fixed 15 bugs across the two platforms. They included a tab that silently did nothing from a pushed screen, taps falling through a pinned header, controls overlapping at accessibility text sizes, state lost when an activity was recreated, a search field that treated whitespace as a query, and several per-frame allocation hot spots.

## Limits

- Native UI tests take about one to three seconds a step. A night is a few thousand steps, not millions. The skill leans on coverage-guided picking and deterministic sweeps to make up for it.
- Shrinking is done by the agent by hand. Bombadil does it by search.
- Runs against a live backend do not always replay exactly from a seed.
- Performance numbers from debug builds and simulators are for comparing before and after, not for quoting.
- It has been proven on iOS with XCUITest and Android with Compose. The method carries to anything with a readable accessibility tree, but those are the two with reference notes.

## What is in the repository

```
skills/goldberry/
  SKILL.md                      the method
  references/properties.md      property catalogue, thresholds, known false positives
  references/ios-xcuitest.md    building the explorer with XCUITest
  references/android-compose.md building it with Compose and instrumented tests
  references/device-care.md     borrowing someone's phone and giving it back
  references/report-template.md the final report
```

## License

MIT, see `LICENSE`. Bombadil is a separate project with its own license and trademarks, owned by Antithesis.
