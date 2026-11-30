# northstar — Bookins.io AI Application Blueprint

- **Organization:** northstar_digital
- **Live Origin:** `https://northstar.apps.bookins.io`
- **Web Template / Archetype:** `default` (Standard PermSet Member Portal (Default MEAN + Nginx))
- **Theme Palette:** `emerald_commerce`
- **Generation Engine:** Bookins Role-Aware Archetype Compiler

---

## 1. Configured PermSet Generation Roles (No-Code Bookins Registry)

These roles are automatically registered on your Bookins.io client record (`collections.clients.permsetRoles`) and appear in **Bookins.io -> Add Permset -> Creation Mode** without requiring any code changes:

- **Member** (`roleKey: "member"`, policy: `self_enroll`): Standard origin-scoped member access.

---

## 2. Web Template Questionnaire Answers

- Default template configuration.

---

## 3. Uploaded Brand & Image Assets (`src/assets/uploads/`)

- `assets/uploads/sacred_cows_human_agency_hero.jpg` (public URL: `https://bookins.io/api/paas/assets/northstar/sacred_cows_human_agency_hero.jpg`, slot: `hero`, alt: "big test")

---

## 4. Assembled Application Specification Prompt

```text
Build a full-stack MEAN + Nginx web application for "northstar" (Organization: "northstar_digital", Origin: https://northstar.apps.bookins.io).

1. SELECTED WEB TEMPLATE & PURPOSE: Standard PermSet Member Portal (Default MEAN + Nginx)
   - Headline: northstar digital is the best
   - Primary Goal: to build a consulting practice on
   - Theme Palette: emerald_commerce

2. TEMPLATE QUESTIONNAIRE ANSWERS:
   - Standard multi-role PermSet member portal configuration

3. PERMSET PROTOCOL ROLES & ACCESS CONTROL:
   Every user must hold a public amihuman humanity badge plus one of these origin-scoped private PermSets (https://northstar.apps.bookins.io):
  1. Standard Origin-Scoped Member PermSet (roleKey: "member")

4. KEY FEATURES & WORKSPACE BEHAVIOR (/home & /api/records):
   - Public landing page with PermSet Member Login and /join self-enrollment
   - Protected /home member workspace with isolated MongoDB CRUD (/api/records)
   - Top-right Disclosed Credentials dropdown showing public amihuman + private origin PermSet

5. UPLOADED BRAND & IMAGE ASSETS (src/assets/uploads/):
  - assets/uploads/sacred_cows_human_agency_hero.jpg (placement: hero, alt: "big test")
```
