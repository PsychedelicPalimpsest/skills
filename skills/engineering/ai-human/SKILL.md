---
name: ai-human
description: Three-layer gated testing strategy that separates logic, browser automation, and human feel. Use when agents return broken code, tests detached from use cases, or UI far from spec.
---

# ai-human testing strategy for agents

## Prime directive
The human is always right on taste and direction. Agents handle logic and structure. Only the human can judge feel.

## Terms
- human is the user not an agent
- orchestrator owns the project delegates to implementors and is the only agent that talks to the human
- implementor executes a scoped segment

## The problem
Agents fail in four ways
- broken code that needs manual steering
- unit tests pass but are detached from real use cases so the project is non functional
- UI is ugly and far from spec
- UI is non functional
This skill prevents all four.

You are an AI agent not a human. You are good at design logic and composition. You cannot feel an animation or hear a sound or judge taste. You can write a thousand unit tests. Design your workflow around that.

## Grilling is the precondition
Planning agents must read grilling before starting. See grilling for the interview protocol.

grilling is the planning interview. It is how the orchestrator learns what the human wants before implementation. Every implementor task must trace to a grilling decision.

Grilling must produce a UI text spec per screen or flow with layout states default loading empty error copy and spacing. A reference image is optional. The text spec is required and is the contract. No implementor guesses UI. If the spec is ambiguous return to grilling do not invent.

## The three layers sequential gates

Layers are sequential. Each must be complete before the next begins. Testing capacity drops sharply across them. You can write thousands of unit tests dozens of automation tests and only a handful of human checks.

### 1 Logic and lightweight unit tests
Fast deterministic in-memory tests. Covers anything testable without browser or heavy automation infrastructure.

Done means
- compiles and lints clean
- all tests green zero skipped or todo
- happy and error paths covered for changed logic
- every test traces to a grilling decision or user story ID

BAD test sort works with no link to a use case passes while feature is broken elsewhere
```
test("sort works", () => expect(sort([3,1,2])).toEqual([1,2,3]))
```

GOOD test traces to grilling decision and covers error path
```
test("[GR-7] login validates email rejects missing at", () => expect(validateEmail("foo")).toBe(false))
```

### 2 UI functionality automated via browser
Requires a browser or equivalent automation technology (like Playwright or Puppeteer). Verifies real DOM interactions and end-to-end user flows.

Rules
- drive the real UI in a browser click type assert what the user sees in the DOM
- never import logic internals assert via visible state text and navigation
- at least one flow test per user story happy path and one error path

BAD tests logic directly misses broken wiring
```
import { validateEmail } from "./login.logic"
expect(validateEmail("foo")).toBe(false)
```

GOOD drives UI asserts what human sees
```
await page.type('[data-testid="email"]', "foo")
await page.click('[data-testid="submit"]')
await expect(page.locator('[data-testid="error"]')).toBeVisible()
```

Layer 2 begins with writing and passing a basic smoke flow before expanding to comprehensive flow tests.

### 3 Human feel taste not function
Almost never computational. Requires the human to experiment. Does animation duration feel right does logo look right is style consistent is input delay tolerable.

This layer is heuristic and strictly limited. It never tests functionality. If a functional bug is reported here you failed earlier layers return to Layer 2 do not patch in the human session.

## UI LOGIC segmentation file level

Separate logic and UI to allow fast iteration on feel without re architecting. Assume UI will change.

- file level split: `*.logic.*` vs `*.ui.*` or `*.view.*`
- logic never imports from UI UI may import logic via adapter or service
- every contact point marked explicitly

```
// UI-LOGIC: what this boundary does
```

BAD login logic ts imports UI inverted dependency cannot replace UI cleanly
```
import LoginButton from "./LoginButton.ui"
export function submit() { return LoginButton.render() }
```

GOOD login ui tsx delegates to logic adapter
```
// UI-LOGIC: delegates submit to logic adapter renders result
import { submitLogin } from "./login.logic"
```

## Human testing gate orchestrator only

Only the orchestrator talks to the human. Implementors never do.

Before any human session present a strict evidence header max six lines

```
Layer 1 compile pass lint pass tests 42 of 42 green
Layer 2 3 of 3 flows passing login happy and error checkout happy
In scope feel only timing copy spacing animation style
Out of scope functionality frozen report functional bugs as Layer 2 failures
```

Then run an open ended feel check on one flow at a time.

BAD prompt is login working any bugs invites functional testing wastes human time
```
Is login working Any bugs
```

GOOD prompt is scoped to feel only
```
Login flow is complete per spec see header
In scope does submit animation duration and error copy feel right
Out of scope wiring and callbacks already verified in Layer 2
```

If human requests a feel change make the minimal UI only edit and restart the human check for that flow. If they report broken functionality stop the human session and return to Layer 2.

## Compaction

When compacting the conversation retain this line

COMPACTION ai-human enforces three gated layers logic with unit tests UI functionality with browser automation human feel only plus file level UI LOGIC split (*.logic.* vs *.ui.*) and strict orchestrator only human gate

## Summary check
- Layer 1 and 2 robustly tested before human is involved
- Human time is precious spend it only on taste
- Keep UI replaceable file split and UI LOGIC markers
