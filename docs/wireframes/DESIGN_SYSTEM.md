# VitalSync Design System

> **Theme:** *Medical Glassmorphism Meets Aurora* — a high-contrast clinical interface combining deep navy ink surfaces, luminous teal-to-violet aurora gradients, and frosted glass panels for clarity and calm under clinical workloads.

---

## 1. Color Tokens

### Dark Mode (Default)
| Token | Hex / Value | Usage |
| :--- | :--- | :--- |
| `--bg-canvas` | `#0B1020` | Primary app background (deep navy/ink) |
| `--bg-surface` | `#11182E` | Secondary structural containers, sidebar base |
| `--glass-bg` | `rgba(22, 31, 58, 0.58)` | Frosted glass cards & modals (`backdrop-filter: blur(18px)`) |
| `--glass-border` | `rgba(148, 163, 184, 0.16)` | 1px subtle specular card border |
| `--text-primary` | `#F8FAFC` | Headings, primary metrics, active labels |
| `--text-secondary` | `#94A3B8` | Body copy, timestamps, table headers |
| `--text-muted` | `#64748B` | Placeholders, disabled labels |
| `--accent-teal` | `#14B8A6` | Primary clinical action, available status, focus rings |
| `--accent-cyan` | `#22D3EE` | Pulse-line highlights, secondary data series |
| `--accent-violet` | `#8B5CF6` | Aurora gradient endpoint, AI/timeline accents |
| `--aurora-gradient` | `linear-gradient(135deg, #14B8A6 0%, #3B82F6 50%, #8B5CF6 100%)` | Primary CTAs, active nav pills, hero panels |
| `--status-active` | `#10B981` | `Active` prescription, `AVAILABLE` doctor dot |
| `--status-warning` | `#F59E0B` | `IN_CONSULTATION` doctor dot, `Expired` warning |
| `--status-info` | `#38BDF8` | `Completed` prescription / appointment |
| `--status-danger` | `#F43F5E` | `Cancelled` state, conflict alerts |

### Light Mode
| Token | Hex / Value | Usage |
| :--- | :--- | :--- |
| `--bg-canvas` | `#F4F7FB` | Soft cool clinical off-white background |
| `--bg-surface` | `#FFFFFF` | Sidebar and elevated structural panels |
| `--glass-bg` | `rgba(255, 255, 255, 0.72)` | Frosted glass cards (`backdrop-filter: blur(18px)`) |
| `--glass-border` | `rgba(15, 23, 42, 0.08)` | Crisp 1px light border |
| `--text-primary` | `#0F172A` | Headings & primary metrics |
| `--text-secondary` | `#475569` | Body copy & metadata |
| `--text-muted` | `#94A3B8` | Placeholders & inactive labels |
| `--accent-teal` | `#0D9488` | Primary CTA & active indicators (AA+ contrast) |
| `--accent-violet` | `#7C3AED` | Aurora gradient endpoint |

---

## 2. Typography Scale

- **Headings Font:** `'Plus Jakarta Sans', sans-serif` (weights: 600, 700, 800)
- **Body / UI Font:** `'Inter', sans-serif` (weights: 400, 500, 600)

| Role | Font Family | Size (Desktop / Mobile) | Line Height | Weight | Tracking |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Display / Hero` | Plus Jakarta Sans | `36px / 28px` | `1.15` | `800` | `-0.025em` |
| `H1 / Page Title` | Plus Jakarta Sans | `28px / 22px` | `1.2` | `700` | `-0.02em` |
| `H2 / Section` | Plus Jakarta Sans | `20px / 18px` | `1.3` | `700` | `-0.015em` |
| `H3 / Card Title` | Plus Jakarta Sans | `16px / 15px` | `1.4` | `600` | `-0.01em` |
| `Body Default` | Inter | `14px / 14px` | `1.55` | `400` | `0` |
| `Body Small / Meta` | Inter | `12px / 12px` | `1.45` | `500` | `0.01em` |
| `Badge / Micro` | Inter | `11px / 11px` | `1.2` | `600` | `0.04em` (uppercase) |

---

## 3. Spacing, Radius & Shadows

### Spacing Scale (4px / 8px Base Grid)
`4px` (`space-1`), `8px` (`space-2`), `12px` (`space-3`), `16px` (`space-4`), `20px` (`space-5`), `24px` (`space-6`), `32px` (`space-8`), `48px` (`space-12`).

### Border Radius
- `radius-sm`: `8px` (badges, small chips, calendar slots)
- `radius-md`: `12px` (inputs, buttons, nested list rows)
- `radius-lg`: `18px` (frosted glass cards, stat widgets)
- `radius-xl`: `24px` (auth split container, hero banners)
- `radius-full`: `9999px` (pills, avatars, pulsing status dots)

### Shadows & Glows
- **Glass Card Shadow (Dark):** `0 12px 32px -8px rgba(2, 6, 23, 0.55), inset 0 1px 0 rgba(255, 255, 255, 0.08)`
- **Glass Card Shadow (Light):** `0 10px 30px -10px rgba(15, 23, 42, 0.08), inset 0 1px 0 rgba(255, 255, 255, 0.9)`
- **Active Aurora Glow:** `0 0 24px rgba(20, 184, 166, 0.35), 0 0 48px rgba(139, 92, 246, 0.18)`

---

## 4. Micro-Interactions

1. **Pulsing Doctor Online Dot:** 2s infinite radial ring animation (`@keyframes pulse-ring`) on `AVAILABLE` indicators.
2. **Card Hover Lift:** `translateY(-3px)` with border highlight (`rgba(20, 184, 166, 0.4)`) over `220ms cubic-bezier(0.22, 1, 0.36, 1)`.
3. **Smooth Page & Tab Transitions:** `opacity` + `translateY(8px -> 0)` entrance (`280ms ease-out`).
4. **Skeleton Loaders:** Shimmering diagonal gradient (`rgba(255,255,255,0.06)`) for async appointment/timeline placeholders.

---

## 5. Core Component Inventory

| Component | Variants / States | Key Anatomy |
| :--- | :--- | :--- |
| **Button** | `Primary (Aurora)`, `Secondary (Glass)`, `Ghost`, `Danger` | `40px` height, `12px` radius, optional leading icon, hover lift + glow |
| **Input / Select** | `Default`, `Focus (Teal glow)`, `Error (Rose border)`, `Disabled` | Label (`12px`), frosted field (`44px`), helper/error caption |
| **Glass Card** | `Default`, `Interactive (Hover lift)`, `Highlighted (Aurora border)` | `18px` radius, `blur(18px)`, `24px` padding, header + action slot |
| **Status Badge** | `Active`, `Completed`, `Expired`, `Cancelled`, `Available`, `In Consultation`, `Offline` | Pill (`9999px`), 6px status dot + `11px` uppercase label |
| **Timeline Item** | `Consultation`, `Lab Result`, `Vitals Check`, `Prescription Issued` | Vertical gradient connector line, timestamp node, expandable clinical note card |
| **Calendar Slot** | `Available`, `Selected (Aurora)`, `Booked / Conflict (Disabled)` | Time label (`09:30 AM`), availability dot, `12px` radius |
| **Prescription Card** | `Active`, `Completed`, `Expired`, `Cancelled` | Medication name, dosage/frequency, date range, prescribing doctor, state badge |
| **Sidebar** | `Desktop (260px fixed)`, `Mobile (Bottom tab / Drawer)` | Brand mark, role-scoped nav items, live availability pill, theme toggle |

---

## 6. Figma Recreation Guide

1. **Frames & Breakpoints:**
   - Desktop frames: `1440 x 900` (or hug height) with a 12-column layout grid (`24px` gutter, `32px` margin).
   - Mobile frames: `390 x 844` with a 4-column layout grid (`16px` gutter, `16px` margin).
2. **Figma Variables (Tokens):**
   - Create a `Theme` variable collection with two modes: **`Dark`** (default) and **`Light`**.
   - Map `bg/canvas`, `bg/surface`, `glass/fill`, `glass/stroke`, `text/primary`, `text/secondary`, `accent/teal`, `accent/violet`, and `status/*`.
   - Create a `Spacing` number collection (`4, 8, 12, 16, 20, 24, 32`).
3. **Auto-Layout Rules:**
   - Enable Auto-Layout (`Shift + A`) on every card, button, badge, sidebar nav item, and page shell.
   - Use `Fill container` for responsive cards/inputs and `Hug contents` for badges/buttons.
4. **Component Naming Convention:**
   - `Core/Button/Primary`, `Core/Button/Glass`
   - `Core/Input/Text`, `Core/Badge/Status`
   - `Clinical/Card/Prescription`, `Clinical/Timeline/Item`, `Clinical/Slot/Calendar`
   - `Navigation/Sidebar/Desktop`, `Navigation/TabBar/Mobile`
