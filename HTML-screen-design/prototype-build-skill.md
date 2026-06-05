# Prototype Build Skill

How to build a fully functional HTML prototype in Next.js using the Agentic design system — from a flow document to a working clickable app.

This skill is built from lessons learned building real prototypes. Every phase exists because skipping it caused a real bug or wasted significant context.

---

## Requirements before starting

You need all of the following before writing a single line of code:

| Requirement | What it is |
|---|---|
| Flow document | Screen names, fields, actions, navigation, copy, validation rules |
| Component quick-reference | `Machine Readable/component-quick-reference.md` — scan all 35 components upfront |
| Component directory | `Machine Readable/component-directory.md` — maps every component to its Figma node and Storybook path |
| Token reference | `agentic-design-system.md` — spacing, colors, radius, typography |
| Layout patterns | `HTML-screen-design/layout-patterns.md` — copy-paste HTML for app shell, forms, tables, etc. |
| Running Storybook | `http://localhost:6006` — verify components before using them |

---

## Phase 0 — Plan before touching code

**Read the flow document completely.** Do not start coding until you have answered every question below.

### Screen inventory

List every screen, its route, and the primary action that exits it:

```
Screen name   | Route                  | Exit action → destination
Login         | /prototype/[app]/login | Submit → /home
Home          | /prototype/[app]/home  | Card tap → /jobs
```

### Component mapping

For each screen, identify which system components to use **before writing any JSX**. Scan `Machine Readable/component-quick-reference.md` first — it covers all 35 components on one page. Then look up each component's exact prop names in its meta.json `implementation.exports` field.

```
Screen: Login
  email field   → Input — props: id, type, placeholder, value, onChange, aria-invalid
  login button  → Button variant=default (sole CTA = always primary)
  error state   → Alert variant=destructive (AlertTitle + AlertDescription + icon — never raw text)
```

**Rule: if a component exists in the system, use it. Never build a raw div that replicates a component.**

### Icon verification

Before writing any icons, confirm exact names exist. Guessing icon names causes TypeScript errors and fix cycles:

```bash
node -e "const i = require('@untitledui/icons'); console.log(Object.keys(i).filter(k => k.toLowerCase().includes('folder')))"
```

Run one query per icon group, capture all names you need, then write the import once.

### Navigation map

Draw the flow before coding transitions:

```
/login → [success] → /home
/home  → [my schedule] → /jobs
```

### Mock data file

Plan all data in one `mock-data.ts` file before building any screen. Never hardcode display strings inside components.

---

## Phase 1 — Shell setup

### File structure

```
src/app/prototype/[app-name]/
  layout.tsx       ← mobile or desktop shell
  page.tsx         ← redirect to first screen
  mock-data.ts     ← all mock data
  use-portal.ts    ← portal hook (mobile shell only)
  login/page.tsx
  home/page.tsx
  ...
```

### Mobile vs desktop shell

**For mobile prototypes (390px):** the phone frame must include a `#portal-root` div and use `transform: translateZ(0)` + `isolation: isolate` — otherwise Radix overlays (AlertDialog, Sheet, Popover, Drawer) escape the frame.

```tsx
// layout.tsx
style={{ transform: 'translateZ(0)', isolation: 'isolate' }}
// Inside the frame div, after content:
<div id="[app-name]-portal-root" />
```

```ts
// use-portal.ts
export function usePortal() {
  const [container, setContainer] = React.useState<HTMLElement | null>(null)
  React.useEffect(() => {
    setContainer(document.getElementById('[app-name]-portal-root'))
  }, [])
  return container
}
```

Pass `container={portal}` to every `AlertDialogContent`, `SheetContent`, `DrawerContent`, `PopoverContent`.

**For desktop prototypes:** standard `min-h-screen` layout. No portal override needed.

---

## Phase 2 — Mock data

Define all mock data before building any screen. Keep it in one file. Import into every page — never hardcode strings inline.

---

## Phase 3 — Build screens

Build one screen at a time. **Write the full file first, then run `tsc --noEmit` once and fix all errors together.** Running tsc after every individual fix multiplies token cost significantly.

### Per-screen checklist

**Before writing JSX:**
- [ ] Confirm component exists — scan `Machine Readable/component-quick-reference.md`
- [ ] Get exact prop names from `meta.json → implementation.exports` (faster than reading full markdown)
- [ ] Confirm all icon names exist — run the icon query from Phase 0
- [ ] Identify correct variant, size, and state from the spec — not from memory

**While writing JSX:**
- [ ] Use system components — no custom divs that replicate existing components
- [ ] All colors: `var(--color-*)` — no hardcoded hex or Tailwind color utilities
- [ ] All spacing: Tailwind utilities (`p-3`, `gap-2`) — not `var(--spacing-*)` in className
- [ ] Icons: `@untitledui/icons` only, PascalCase, `h-4 w-4` for body-context inline icons
- [ ] `aria-invalid`: always `condition || undefined` — never pass `false`
- [ ] Helper components (Section, Row, Card wrappers): **defined outside the page function** — never inside

**After writing the full file:**
- [ ] Run `npx tsc --noEmit --skipLibCheck` once
- [ ] Fix all errors in one pass before moving to the next screen

**Navigation:**
- [ ] All button/card clicks call `router.push('/prototype/[app]/[screen]')`
- [ ] Back buttons call `router.back()`

---

## Token rules — quick reference

**Colors (always CSS vars):**
```tsx
text-[var(--color-background-default-foreground)]  // primary text
text-[var(--color-text-secondary)]                 // supporting text
text-[var(--color-icon-muted)]                     // inline icons alongside text
bg-[var(--color-surface-default)]                  // card/panel surfaces
bg-[var(--color-background-default)]               // page canvas
border-[var(--color-border-default)]               // card borders
```

**Icons:**
- Standalone icon → `color/icon/default`
- Alongside muted text → `color/icon/muted`
- Status context → `color/icon/success` / `color/icon/danger` etc.
- Never use `color/text/*` on icons — different semantic group
- Body-context size → `h-4 w-4` (16px) · small/label → `h-3 w-3` (12px)

**`aria-invalid`:**
```tsx
// ✅ attribute absent when false — no red border
aria-invalid={someCondition || undefined}

// ❌ aria-invalid="false" still triggers [aria-invalid] CSS selector
aria-invalid={someCondition}
```

**Validation timing:** show invalid state on blur, not on keystroke:
```tsx
const [touched, setTouched] = React.useState(false)
<Input onBlur={() => setTouched(true)} aria-invalid={(touched && !isValid) || undefined} />
```

---

## Phase 4 — Self-audit before sharing

### Component audit
- [ ] No custom divs replicating system components (Card, Alert, Item, Badge)
- [ ] All Alert instances use AlertTitle + AlertDescription + icon
- [ ] All Badge instances contain only the value, not a label+value pair
- [ ] All sole CTAs use primary button — no outline as the only button
- [ ] All Item rows use the Item component — not manual flex divs

### Token audit
- [ ] No hardcoded hex colors or Tailwind color utilities
- [ ] Icons use `color/icon/*` tokens, not `color/text/*`
- [ ] Icon size is `h-4 w-4` in body contexts
- [ ] `aria-invalid` uses `|| undefined` everywhere

### React audit
- [ ] No components defined inside other components (causes focus loss on rerender)
- [ ] All helper components defined at module level
- [ ] Validation errors show on blur, not on keystroke

### Mobile shell audit (if applicable)
- [ ] `transform: translateZ(0)` + `isolation: isolate` on phone frame
- [ ] `#[app]-portal-root` div exists inside the frame
- [ ] All overlay components pass `container={portal}`

### Navigation audit
- [ ] Every CTA navigates correctly
- [ ] Back buttons work
- [ ] Empty/error states are reachable

---

## Common mistakes and fixes

| Mistake | Root cause | Fix |
|---|---|---|
| TS errors on icon names | Assumed names without checking | Run icon query in Phase 0 before writing any import |
| Multiple tsc fix cycles | Fixing one error at a time | Write full file first, run tsc once, fix all together |
| Alert shows plain text | Skipped Alert spec | Always use AlertTitle + AlertDescription + icon |
| Dialog escapes phone frame | No portal root | Add `transform: translateZ(0)` + portal root + `container={portal}` |
| Textarea loses focus on keystroke | Helper component defined inside page function | Define all helper components outside the page function |
| Red border on valid field | `aria-invalid={false}` | Use `aria-invalid={condition \|\| undefined}` |
| Wrong button style | Habit — "back = outline" | Single CTA = primary. Outline only when paired with primary |
| Custom div instead of Card | Didn't check component directory | Scan component-quick-reference before building any container |
| Icon wrong color | Parent text color cascading | Explicitly set `text-[var(--color-icon-*)]` on every icon |
| Validation fires on keystroke | No `touched` state | Use `onBlur` + `touched` for all validation display |

---

## Related documents

| Document | When to read |
|---|---|
| `Machine Readable/component-quick-reference.md` | Phase 0 — scan all 35 components before mapping |
| `Machine Readable/component-directory.md` | Phase 0 — get Figma node, Storybook path, tsx file |
| `Machine Readable/artifacts/components/[name].meta.json` | Phase 3 — get exact prop names from `implementation.exports` |
| `HTML-screen-design/layout-patterns.md` | Phase 1 — copy-paste shells for app shell, forms, auth page |
| `HTML-screen-design/screen-stories-guide.md` | Phase 1 — file structure, naming |
| `HTML-screen-design/flow-guide.md` | Multi-step flow composition |
| `agentic-design-system.md` | Token architecture, spacing scale, color semantic rules |
