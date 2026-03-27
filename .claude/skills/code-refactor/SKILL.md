---
name: code-refactoring
description: Behavior-preserving refactoring playbook integrating YAGNI, KISS, DRY, SOLID, and safe workflows (tests, tiny steps, seams) to improve maintainability without changing behavior.
source: wshobson/agents
license: MIT
---

# Code Refactoring

Refactoring is **changing internal structure without changing observable behavior**. Core strategy: **tiny steps + frequent verification** (tests, checks, reviews).

## Goals

- Improve readability and local reasoning
- Reduce coupling, increase cohesion
- Lower change cost for the next feature/bugfix
- Keep behavior identical (or intentionally change behavior behind an explicit flag/commit)

## Non-goals

- Rewriting for aesthetics alone
- “Architecting for the future”
- Refactoring without a safety net (tests/observability/rollback plan)
- Turning every design into SOLID “perfect” abstractions

---

# Guiding Principles (Practical Rules)

## YAGNI (Avoid speculative generality)
- Refactor **toward the next concrete change**, not hypothetical requirements.
- Prefer “just enough design” + continuous refactoring over pre-built frameworks.
- If you can’t name the imminent use-case, treat it as out of scope.

**Heuristic:** “Support the change you’re making today; leave extension points only where they already pay rent.”

## KISS (Optimize for simplicity)
- Prefer the simplest solution that preserves behavior and keeps options open.
- Reduce branching, indirection, and custom abstractions.
- Make dependencies obvious; avoid cleverness.

**Heuristic:** If you need a comment to explain control flow, simplify the control flow.

## DRY (Remove duplication of *knowledge*, cautiously)
- Duplicate *knowledge* (rules, formats, protocols) is the expensive kind.
- Some duplication is acceptable when patterns are still forming.

### Rule of Three (anti–wrong abstraction)
- 1st time: do it
- 2nd time: tolerate duplication (note it)
- 3rd time: refactor to an abstraction

**Heuristic:** Don’t extract an abstraction until you can describe the shared concept clearly.

## SOLID (Use when it reduces coupling and improves changeability)
SOLID is a toolbox, not a checklist. Apply selectively:

- **S**RP: One module/class has one reason to change.
- **O**CP: Extend behavior via new code, not by editing stable code (when extension is frequent).
- **L**SP: Subtypes must remain substitutable (avoid “is-a” abuse).
- **I**SP: Prefer small, focused interfaces; don’t force unused methods.
- **D**IP: Depend on abstractions; inject high-volatility dependencies (IO, network, DB).

**Heuristic:** Apply SOLID where change frequency is high and coupling is painful.

---

# When to Refactor

## Good times
- **Before adding a feature**: make the change easy, then make the easy change
- **After getting tests passing**: red-green-refactor
- When you see a recurring smell that slows development
- During code review feedback, when changes are small and safe
- When a bug reveals confusing structure (clean the “crime scene”)

## Avoid / postpone when
- No tests *and* no time to create characterization tests or add observability
- Tight deadlines with no rollback plan
- Code will be deleted/replaced soon (YAGNI)
- You don’t understand the behavior and can’t lock it down

---

# Safe Refactoring Workflow (Battle-tested)

## 0) Set intent and boundaries (2–5 minutes)
- What is the concrete goal? (readability, remove duplication, split responsibilities, etc.)
- What must remain unchanged? (inputs/outputs, side effects, perf envelope)
- What is the rollback plan? (revert commit, feature flag, canary)

## 1) Establish a safety net
Pick one or more:
- Existing unit/integration tests
- Add/extend tests around the area you’ll touch
- If tests are missing: add **characterization tests** around current behavior
- Add temporary logging/metrics to validate behavior in staging (remove afterward)

## 2) Work in tiny, reversible steps
- One refactoring at a time
- Run tests after each step
- Keep diffs reviewable
- Commit frequently with refactor-only commits

## 3) Prefer “mechanical” refactors first
- Rename for clarity
- Extract variable / method
- Inline dead indirection
- Move function to the best owner
- Replace magic numbers with constants
- Replace nested conditionals with guard clauses

## 4) Re-evaluate design using principles
- Did you accidentally violate KISS with an abstraction?
- Did you introduce future-proofing (YAGNI violation)?
- Is the duplication actually “knowledge duplication” (DRY), or just similar code that may diverge?

## 5) Finalize
- Remove temporary scaffolding (logs, flags, dead code)
- Ensure naming matches domain language
- Ensure test suite remains fast and meaningful

---

# Refactoring Decision Cheatsheet

- **Hard to test?** Create seams / isolate IO / inject dependencies (DIP).
- **Lots of branching?** Use guard clauses, extract predicates, consider polymorphism/strategy only if it simplifies.
- **Same rule in many places?** DRY it (often by extracting “knowledge” to one place).
- **Big class / God object?** SRP: extract cohesive components, move methods by ownership.
- **API is hard to use correctly?** ISP: split interfaces; hide sharp edges behind focused methods.

---

# Common Code Smells & Fixes

## Long Methods (SRP/KISS)
```typescript
// BEFORE: Method doing too much
function processOrder(order: Order) {
  // 100 lines of validation, calculation, notification, logging...
}

// AFTER: Extract into focused methods
function processOrder(order: Order) {
  validateOrder(order);
  const total = calculateTotal(order);
  saveOrder(order, total);
  notifyCustomer(order);
}
````

## Deeply Nested Conditionals (KISS)

```typescript
// BEFORE: Arrow code
function getDiscount(user: User, order: Order) {
  if (user) {
    if (user.isPremium) {
      if (order.total > 100) {
        if (order.items.length > 5) {
          return 0.2;
        }
      }
    }
  }
  return 0;
}

// AFTER: Guard clauses
function getDiscount(user: User, order: Order) {
  if (!user) return 0;
  if (!user.isPremium) return 0;
  if (order.total <= 100) return 0;
  if (order.items.length <= 5) return 0;
  return 0.2;
}
```

## Primitive Obsession (SRP)

```typescript
// BEFORE: Primitives everywhere
function createUser(name: string, email: string, phone: string) {
  if (!email.includes('@')) throw new Error('Invalid email');
}

// AFTER: Value objects
class Email {
  constructor(private value: string) {
    if (!value.includes('@')) throw new Error('Invalid email');
  }
  toString() { return this.value; }
}

function createUser(name: string, email: Email, phone: Phone) {
  // Email is already validated
}
```

## Feature Envy (Cohesion)

```typescript
// BEFORE: Method uses another object's data extensively
function calculateShipping(order: Order) {
  const address = order.customer.address;
  const weight = order.items.reduce((sum, i) => sum + i.weight, 0);
  const distance = calculateDistance(address.zip);
  return weight * distance * 0.01;
}

// AFTER: Move behavior nearer to the data
class Order {
  calculateShipping() {
    return this.totalWeight * this.customer.shippingDistance * 0.01;
  }
}
```

## Duplicated Logic (DRY + Rule of Three)

```typescript
// BEFORE: Knowledge duplicated across call sites
const tax1 = subtotal * 0.13;
const tax2 = amount * 0.13;

// AFTER: Single authoritative rule
const HST_RATE = 0.13;
function hst(amount: number) { return amount * HST_RATE; }
```

> Note: If duplication is only *structural* and likely to diverge soon, don’t force an abstraction yet (Rule of Three).

---

# Refactoring Techniques (with principle links)

## Rename Symbol (Clarity)

* Rename variables/functions to match domain language.
* Prefer precise names over short names (but avoid essays).

## Extract Method (SRP/KISS)

* Identify a block that does one thing
* Extract with a descriptive name
* Keep parameters minimal; pass whole objects only when cohesive

## Introduce Parameter Object (KISS / API ergonomics)

```typescript
// BEFORE: Too many parameters
function searchProducts(
  query: string,
  minPrice: number,
  maxPrice: number,
  category: string,
  inStock: boolean,
  sortBy: string,
  sortOrder: string
) { /* ... */ }

// AFTER: Parameter object
interface SearchParams {
  query: string;
  priceRange: { min: number; max: number };
  category?: string;
  inStock?: boolean;
  sort?: { by: string; order: 'asc' | 'desc' };
}

function searchProducts(params: SearchParams) { /* ... */ }
```

## Replace Conditional with Polymorphism (OCP, only if it simplifies)

Use when:

* You have stable variants with different behavior
* Adding a new variant is common
* It reduces branching and improves readability

```typescript
// BEFORE
function getArea(shape: Shape) {
  switch (shape.type) {
    case 'circle': return Math.PI * shape.radius ** 2;
    case 'rectangle': return shape.width * shape.height;
    case 'triangle': return shape.base * shape.height / 2;
  }
}

// AFTER
interface Shape { getArea(): number; }

class Circle implements Shape {
  constructor(private radius: number) {}
  getArea() { return Math.PI * this.radius ** 2; }
}

class Rectangle implements Shape {
  constructor(private width: number, private height: number) {}
  getArea() { return this.width * this.height; }
}
```

## Replace Magic Numbers with Constants (Readability/DRY)

```typescript
const MINIMUM_AGE = 18;
const DISCOUNT_THRESHOLD = 50;
const STANDARD_DISCOUNT = 0.1;

if (user.age >= MINIMUM_AGE && order.total >= DISCOUNT_THRESHOLD) {
  applyDiscount(order, STANDARD_DISCOUNT);
}
```

---

# Legacy-Code Refactoring Playbook

## If there are no tests

1. Add **characterization tests** to lock current behavior
2. Create **seams** to break hard dependencies (DB, time, network)
3. Refactor behind the seam, keeping behavior identical
4. Replace/upgrade tests from “characterization” to intent-based tests over time

**Heuristics**

* Prefer extracting pure functions (easy to test)
* Isolate side effects at boundaries
* Keep changes small; avoid “big bang” rewrites

---

# Refactoring Checklist (PR-ready)

## Before

* [ ] Behavior is understood or captured via tests/characterization tests
* [ ] Success criteria is explicit (what gets easier?)
* [ ] Rollback strategy exists (revert, flag, canary)

## During

* [ ] One refactoring per commit (or tightly related set)
* [ ] Tests run after each step
* [ ] No incidental feature changes (YAGNI)
* [ ] Abstractions remain simple (KISS)

## After

* [ ] Tests pass and coverage is meaningful
* [ ] Duplication reduced where it represents *knowledge* (DRY)
* [ ] Responsibilities are clearer (SRP)
* [ ] Public APIs are simpler to use correctly (ISP)
* [ ] Commit messages describe the refactoring intent

---

# Output Expectations (for agents using this skill)

When applying this skill:

* Start by stating the **safety net** (tests/characterization/observability).
* Propose a **tiny-step plan** (2–6 steps).
* Make behavior-preserving edits only.
* Show a focused diff or code snippets.
* Call out tradeoffs using YAGNI/KISS/DRY/SOLID explicitly where relevant.
* End with a short checklist confirming safety + results.

```
