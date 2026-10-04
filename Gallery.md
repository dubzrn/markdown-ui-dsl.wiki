# Gallery

Every example in [`examples/`](https://github.com/dubzrn/markdown-ui-dsl/tree/main/examples) drawn by `mdui svg` in the three built-in styles. Source and rendered output are generated from the same files, so they cannot drift.

## action-tracker-detail

**clean**

![action-tracker-detail, clean style](images/gallery-action-tracker-detail-clean.png)

**wireframe**

![action-tracker-detail, wireframe style](images/gallery-action-tracker-detail-wireframe.png)

**sketch**

![action-tracker-detail, sketch style](images/gallery-action-tracker-detail-sketch.png)

<details><summary>Source: <code>examples/action-tracker-detail.ui.md</code></summary>

```markdown
---
framework: Next.js + TailwindCSS + Shadcn UI
theme: ./design-systems/web-tailwind.md
component: src/app/actions/[id]/page.tsx
---

||| COLUMN |||

[ <-- Back to List ](/actions)

## Action Details: ACT-101

::: CARD :::

||| COLUMN |||

**Action Title**
[ text: Update customer data pipeline ]

=== ROW ===
||| COLUMN |||
**Assignee**
[v] Sarah Jenkins {Sarah Jenkins, Michael Chang, Mark Hart, Emily Blunt}
--- END ---

||| COLUMN |||
**Status**
[v] In Progress {Open, In Progress, Done, Blocked}
--- END ---

||| COLUMN |||
**Due Date**
[ text: 2026-03-15 ]
--- END ---
--- END ---

**Description / Context**
[ text: The current data pipeline to the CRM is showing 5% latency drops during peak hours. Needs optimization on the worker nodes before next sprint. ]

***

**Notifications**
[on] Email assignee on status change
[off] Create calendar event

=== ROW ===
[ Save Changes ](#save)
[ Cancel ](/actions)
--- END ---

--- END ---
--- END ---

--- END ---
```

</details>

## action-tracker-master

**clean**

![action-tracker-master, clean style](images/gallery-action-tracker-master-clean.png)

**wireframe**

![action-tracker-master, wireframe style](images/gallery-action-tracker-master-wireframe.png)

**sketch**

![action-tracker-master, sketch style](images/gallery-action-tracker-master-sketch.png)

<details><summary>Source: <code>examples/action-tracker-master.ui.md</code></summary>

```markdown
---
framework: Next.js + TailwindCSS + Shadcn UI
theme: ./design-systems/web-tailwind.md
component: src/app/actions/page.tsx
---

||| COLUMN |||

=== ROW ===
# Action Tracker
[ + New Action ](/actions/new)
--- END ---

=== ROW ===
[ text: Search actions... ]
[v] Filter by Status {All, Open, In Progress, Done}
--- END ---

::: CARD :::

| ID  | Description                       | Assignee      | Status            | Due Date   | Actions                |
| --- | --------------------------------- | ------------- | ----------------- | ---------- | ---------------------- |
| 101 | Update customer data pipeline     | Sarah Jenkins | (( In Progress )) | 2026-03-15 | [ View ](/actions/101) |
| 102 | Review Q1 compliance audit        | Michael Chang | (( Open ))        | 2026-03-18 | [ View ](/actions/102) |
| 103 | Deploy new agent UI improvements  | Mark Hart     | (( Done ))        | 2026-03-11 | [ View ](/actions/103) |
| 104 | Finalize API architectural assets | Emily Blunt   | (( Open ))        | 2026-03-22 | [ View ](/actions/104) |

--- END ---

--- END ---
```

</details>

## chat-interface

**clean**

![chat-interface, clean style](images/gallery-chat-interface-clean.png)

**wireframe**

![chat-interface, wireframe style](images/gallery-chat-interface-wireframe.png)

**sketch**

![chat-interface, sketch style](images/gallery-chat-interface-sketch.png)

<details><summary>Source: <code>examples/chat-interface.ui.md</code></summary>

```markdown
---
framework: Next.js + TailwindCSS + React Markdown
theme: ./design-systems/web-tailwind.md
component: src/components/ChatInterface.tsx
---

||| COLUMN |||

## AI Assistant
Let's build something amazing together.

***

::: BUBBLE USER :::
Hi! Can you help me write a python script to reverse a string?
--- END ---

::: BUBBLE AGENT :::
Of course! Here is a simple Python script to reverse a string using slicing:

```python
def reverse_string(text):
    return text[::-1]

print(reverse_string("Hello, World!"))
```

Let me know if you need help with anything else!

=== ROW ===
[ Copy Code ](#copy)
[ Run Code ](#run)
--- END ---
--- END ---

::: BUBBLE USER :::
Awesome, that works. What about using a loop instead?
--- END ---

::: BUBBLE AGENT :::
Sure, if you prefer an iterative approach, you can do it like this:

```python
def reverse_string_loop(text):
    reversed_text = ""
    for char in text:
        reversed_text = char + reversed_text
    return reversed_text
```
--- END ---

***

=== ROW ===
[ text: Message the AI assistant... ]
[ Send ](#send)
--- END ---

--- END ---
```

</details>

## login-form

**clean**

![login-form, clean style](images/gallery-login-form-clean.png)

**wireframe**

![login-form, wireframe style](images/gallery-login-form-wireframe.png)

**sketch**

![login-form, sketch style](images/gallery-login-form-sketch.png)

<details><summary>Source: <code>examples/login-form.ui.md</code></summary>

```markdown
---
framework: React + Tailwind CSS
theme: ./design-systems/web-tailwind.md
component: src/components/LoginForm.tsx
---

||| COLUMN |||
::: CARD :::
# Welcome Back
Please log in to continue.

[ text: Email Address ]
[ text: Password ]

=== ROW ===
[x] Remember me
[ Forgot Password? ](#forgot-password)
--- END ---

[ Login ](#login)
--- END ---

=== ROW ===
Don't have an account?
[ Sign Up ](#signup)
--- END ---
--- END ---
```

</details>

## mobile-app-layout

**clean**

![mobile-app-layout, clean style](images/gallery-mobile-app-layout-clean.png)

**wireframe**

![mobile-app-layout, wireframe style](images/gallery-mobile-app-layout-wireframe.png)

**sketch**

![mobile-app-layout, sketch style](images/gallery-mobile-app-layout-sketch.png)

<details><summary>Source: <code>examples/mobile-app-layout.ui.md</code></summary>

```markdown
---
framework: Flutter
theme: ./design-systems/flutter-material.md
component: lib/screens/home_screen.dart
---

::: HEADER :::
=== ROW ===
> space between items
[ IMG: App Logo (small, inverted) ]
### My Dashboard
[ IMG: Notification Bell (icon) ]
--- END ---
--- END ---

||| COLUMN |||

**Welcome back, Mark!**
Here is a summary of your activity today.

::: CARD :::
### Daily Goal
**75% complete**
***
[ View Full Stats ](/stats)
--- END ---

::: CARD :::
### Recent Transactions
- Coffee Shop ($4.50)
- SaaS Subscription ($29.00)
- Grocery Store ($64.20)
--- END ---

--- END ---

::: FOOTER :::
=== ROW ===
|[ Home ]|
[ Search ](/search)
[ Plus Action ](#new)
[ Alerts ](/alerts)
[ Profile ](/profile)
--- END ---
--- END ---
```

</details>

## responsive-layout

**clean**

![responsive-layout, clean style](images/gallery-responsive-layout-clean.png)

**wireframe**

![responsive-layout, wireframe style](images/gallery-responsive-layout-wireframe.png)

**sketch**

![responsive-layout, sketch style](images/gallery-responsive-layout-sketch.png)

<details><summary>Source: <code>examples/responsive-layout.ui.md</code></summary>

```markdown
---
framework: Next.js + TailwindCSS
theme: ./design-systems/web-tailwind.md
component: src/components/ProductPage.tsx
---

# Responsive Layout Example

This spec demonstrates `@breakpoint` responsive directives (Option C).
Each directive scopes design tokens to a viewport size using the blockquote
hint syntax already supported by the DSL. Directives are mobile-first and
additive — `@sm` sets the base, larger breakpoints layer on top.

***

## Page Header

::: HEADER :::
> @sm layout: stacked, gap: compact
> @md layout: row

[ IMG: Brand Logo ]

|[ Products ]| Pricing | About |

[ Login ](#login)
--- END ---

***

## Hero Section

||| COLUMN |||
> @sm padding: compact, text: base
> @lg padding: spacious, text: large

<!-- mdui-disable single-h1 -->
# Build something great.
Responsive design, defined in plain text.

=== ROW ===
> @sm layout: stacked, gap: compact
> @md layout: row, gap: default

[ Get Started ](#cta)
[ View Docs ](/docs)
--- END ---

--- END ---

***

## Product Cards

> @sm layout: stacked, gap: compact
> @md layout: grid-2, gap: default
> @lg layout: grid-3, gap: spacious

- ::: CARD :::
  > @sm padding: compact
  > @lg padding: default

  [ IMG: Feature Icon A ]

  ### Fast
  Optimised for performance at every breakpoint.
  --- END ---

- ::: CARD :::
  > @sm padding: compact
  > @lg padding: default

  [ IMG: Feature Icon B ]

  ### Flexible
  Token-driven layout adapts to any screen size.
  --- END ---

- ::: CARD :::
  > @sm padding: compact
  > @lg padding: default

  [ IMG: Feature Icon C ]

  ### Simple
  Write once in plain Markdown, generate anywhere.
  --- END ---

***

## Side-by-Side Content Block

::: CARD :::
> @sm layout: stacked, padding: compact
> @lg layout: row, padding: default

[ IMG: Product Screenshot (rounded) ]

||| COLUMN |||
## Why Responsive DSL?
Design-system tokens map cleanly to Tailwind responsive prefixes,
Flutter LayoutBuilder constraints, or Bootstrap infix classes —
depending on your target framework.

[ Learn More ](/docs/responsive)
--- END ---

--- END ---

***

::: FOOTER :::
> @sm layout: stacked, gap: compact, text: small
> @md layout: row, gap: default

© 2026 Markdown-UI DSL

[ GitHub ](https://github.com/MegaByteMark/markdown-ui-dsl)
[ License ](/license)
--- END ---
```

</details>

## user-profile

**clean**

![user-profile, clean style](images/gallery-user-profile-clean.png)

**wireframe**

![user-profile, wireframe style](images/gallery-user-profile-wireframe.png)

**sketch**

![user-profile, sketch style](images/gallery-user-profile-sketch.png)

<details><summary>Source: <code>examples/user-profile.ui.md</code></summary>

```markdown
---
framework: Next.js + TailwindCSS + Shadcn UI
theme: ./design-systems/web-tailwind.md
component: src/components/UserProfile.tsx
---

||| COLUMN |||
=== ROW ===
[ IMG: User Avatar (Rounded, Large) ]

||| COLUMN |||
## Jane Doe
(( Pro Member ))
Senior Product Designer at Acme Corp.
--- END ---

[ Edit Profile ](#edit)
--- END ---

***

|[ Personal Info ]| Security | Notifications |

||| COLUMN |||
::: CARD :::
### Account Details
[ text: Full Name ]
[ text: Email Address ]
[v] Role {Admin, Editor, Viewer}

### Preferences
[on] Two-Factor Authentication
[v] App Theme {Light, Dark, System}

[ Save Changes ](#save)
--- END ---

### Recent Activity
- ::: CARD :::
  **Logged in from New Device**
  [ View Details ](#details)
  --- END ---
- ::: CARD :::
  **Updated Subscription Plan**
  [ View Receipt ](#receipt)
  --- END ---
--- END ---
--- END ---
```

</details>
