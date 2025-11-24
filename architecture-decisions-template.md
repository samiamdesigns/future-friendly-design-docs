# Architecture Decisions Template

Use this template to document the reasoning behind non-obvious design system decisions.

---

## Pattern or Decision Name

**Last updated:** YYYY-MM-DD

### What we learned:
[Brief description of the pattern or principle you discovered]

### Why it matters:
[Explain the impact on consistency, clarity, or implementation. How does this affect the team?]

### Implementation notes:
[Provide specifics, edge cases, and examples. Show what this looks like in practice.]

### Documented in:
[Where this decision lives in your system - table name, file location, token set, etc.]

---

## Example Entry

Avoiding Hierarchy-Based Naming
**Last updated:** 2024-11-23 

### What we learned:
Avoid `primary`, `secondary`, `tertiary`, `quaternary` as token or component names. These hierarchy terms describe relative importance that shifts based on context, not intrinsic visual properties. For example, when the preferred action as the "primary" button needs subtle styling, the name contradicts the implementation.

### Why it matters:
- **Context breaks meaning:** A "tertiary" button alone becomes the primary action in that context. Place "secondary" and "tertiary" together, and secondary becomes the primary intended action.
- **Names should be stable:** `strong`, `standard`, `subtle` describe visual emphasis that doesn't change based on the context of how the component is being used. 
- **Scales better:** You don't have to invent "quaternary" or "quinary" - emphasis scales are finite and descriptive.

**The alternative - emphasis naming:**
- `strong` - high visual prominence
- `standard` - default visual weight
- `subtle` - reduced visual prominence

A `strong` button is always the primary intended action when placed next to `standard` or `subtle`. A `standard` button becomes primary when paired only with `subtle`.

**Exceptions:**
- Client vocabulary alignment: If the team calls their logo color "brand primary," that's fine - it matches their mental model.
- The smell test: If you're reaching for `quaternary`, you need a different naming scale that focuses on emphasis or intended use case instead of hierarchy. 

### Implementation notes:
This applies broadly across the token system - component variations, color scales, typography hierarchy. It's a general principle, not a rigid rule.

Where applicable, use emphasis and intent descriptors instead:
- ✓ `action.button.brand.strong`
- ✓ `action.button.neutral.subtle`
- ✗ `action.button.primary`
- ✗ `action.button.secondary`

### Documented in:
Token naming conventions guide, component token structure in Airtable base "DS | Naming is hard"
