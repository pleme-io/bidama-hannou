# bidama-hannou

hannou (反応): reaction — a turn's reactions declared once and rendered as the `hooks` table of guardrail's config: a mark on UserPromptSubmit, a sound on Stop, refused as typed data when misplaced, mis-fielded or repeated

hannou (反応): a blue bidama: reaction — a turn's reactions declared once and rendered as the `hooks` table of guardrail's config

## Use

In a project's Bluefile:

```
source("bidama-hannou", "github:pleme-io/bidama-hannou", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("hannou", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/hannou/hannou.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/hannou` with its history.
