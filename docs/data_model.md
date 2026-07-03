# PipeworkOS — Data Model Reference

**Last updated:** 2026-06-28 (sorta — see note at bottom)
**Owner:** @reuben (me) — ask me before changing anything here, or ask Fatima if I'm asleep
**Status:** mostly correct. the Tuner section is aspirational in places.

---

<!-- TODO: get Mikhail to review the Division section, he built most of that during the Portland job and I'm not 100% sure my diagram matches what's actually in the DB -->

## Overview

Six core entities. They compose like this (roughly):

```
Project
  └── Contract (1:many)
  └── Division (1:many)
        └── Rank (1:many)
              └── Pipe (1:many)

Tuner (independent, assigned at Contract level)
```

If this looks wrong to you, it might be. The old schema had Division sitting under Contract and that caused the Reinholt cathedral nightmare (JIRA-4419). We moved it. Some of the migration scripts still assume the old layout — do not run `migrate_legacy_divisions.py` without talking to me first.

---

## Entities

### `pipe`

The atomic unit. One physical pipe. There are approximately 3–10 million of these in the wild across all tracked organs, we do not have them all yet, that's fine.

| Field | Type | Notes |
|---|---|---|
| `pipe_id` | UUID | PK, generated at insert |
| `rank_id` | UUID FK → `rank.rank_id` | required |
| `note_pitch` | varchar(8) | e.g. "C4", "F#3" — MIDI number also stored separately for sanity |
| `midi_note` | smallint | 0–127 |
| `material` | enum | `tin`, `lead`, `zinc`, `wood`, `gedackt_wood`, `other` |
| `length_mm` | numeric(8,2) | speaking length in millimeters |
| `diameter_mm` | numeric(6,2) | mouth width for flue pipes, null for reeds |
| `mouth_height_mm` | numeric(6,2) | nullable |
| `voicing_pressure_pa` | numeric(8,1) | wind pressure, calibrated per rank usually |
| `foot_hole_mm` | numeric(5,2) | |
| `cut_up_mm` | numeric(5,2) | |
| `is_facade` | boolean | display pipe, not speaking — affects tuning workflows |
| `condition` | enum | `excellent`, `good`, `fair`, `poor`, `missing`, `deaccessioned` |
| `last_tuned_at` | timestamptz | nullable |
| `last_tuned_by` | UUID FK → `tuner.tuner_id` | nullable |
| `spectral_profile_id` | UUID FK | → `pipe_spectral_profiles` table, nullable, that table barely works right now |
| `created_at` | timestamptz | |
| `updated_at` | timestamptz | |
| `legacy_catalog_ref` | varchar(64) | **ALWAYS NULL. See CR-2291 below.** |

**Indexes:** `(rank_id, midi_note)` unique, `(last_tuned_at)` for scheduling queries

---

### `rank`

A set of pipes of the same tonal character across a range of pitches. The Diapason 8', the Bourdon 16', that sort of thing. Organs typically have 10–80+ ranks.

| Field | Type | Notes |
|---|---|---|
| `rank_id` | UUID | PK |
| `division_id` | UUID FK → `division.division_id` | |
| `stop_name` | varchar(128) | human name, e.g. "Principal 8'" |
| `stop_name_original` | varchar(128) | original language name if not English — a lot of these are German or French, Fatima wanted this field |
| `family` | enum | `principal`, `flute`, `string`, `reed`, `mutation`, `mixture` |
| `foot_length` | numeric(4,1) | nominal pitch in feet (8, 4, 2, 16, 32, etc.) |
| `pipe_count` | smallint | computed, also stored because recomputing is annoying |
| `lowest_note` | varchar(8) | |
| `highest_note` | varchar(8) | |
| `wind_pressure_pa` | numeric(8,1) | can override Division-level pressure |
| `is_enclosed` | boolean | inside a swell box? |
| `is_extension` | boolean | derived from another rank's pipes (digital aux situation) |
| `voicer_notes` | text | freeform, sometimes very long, Dmitri loves putting essays in here |
| `created_at` | timestamptz | |
| `updated_at` | timestamptz | |

<!-- the `pipe_count` denormalization was Mikhail's idea and I hated it and then it saved us twice so now I love it -->

---

### `division`

Logical grouping of ranks, corresponds to a manual (keyboard) or the pedal board. Common divisions: Great, Swell, Choir, Positive, Pedal, Solo, Echo. Some organs have more. The Middelburg instrument has eleven, which was a fun discovery at 1am.

| Field | Type | Notes |
|---|---|---|
| `division_id` | UUID | PK |
| `project_id` | UUID FK → `project.project_id` | |
| `division_name` | varchar(64) | e.g. "Great", "Swell", "Pedal" |
| `division_name_original` | varchar(64) | same situation as `stop_name_original` |
| `position_order` | smallint | display order, 1-based |
| `manual_number` | smallint | 1=bottom manual, 2=second, etc. null for pedal |
| `is_pedal` | boolean | |
| `is_enclosed` | boolean | the whole division in a box |
| `base_wind_pressure_pa` | numeric(8,1) | ranks can override this |
| `coupler_targets` | jsonb | list of division_ids this can couple to — I know, jsonb, fight me, Yura |
| `rank_count` | smallint | same denorm as above |
| `created_at` | timestamptz | |
| `updated_at` | timestamptz | |

---

### `project`

A build, restoration, or relocation job. One organ = one project, usually. Sometimes one physical organ gets split across two projects if there was a major rebuild mid-history, which is cursed but true (see the Harrisburg Basilica situation, JIRA-5803).

| Field | Type | Notes |
|---|---|---|
| `project_id` | UUID | PK |
| `project_name` | varchar(256) | |
| `client_org_name` | varchar(256) | church, concert hall, etc. |
| `client_contact_id` | UUID FK → `contacts` | nullable |
| `status` | enum | `prospect`, `quoted`, `contracted`, `in_progress`, `voicing`, `tuning`, `completed`, `archived` |
| `organ_builder` | varchar(128) | original builder name — Casavant, Rieger, Fisk, etc. |
| `build_year` | smallint | original construction year, approximate ok |
| `installation_country` | char(2) | ISO 3166-1 alpha-2 |
| `installation_city` | varchar(128) | |
| `room_acoustic_notes` | text | |
| `total_pipe_count` | integer | this is tracked separately and updated by a trigger I wrote at 3am that I'm nervous about |
| `project_manager_id` | UUID FK → `users` | |
| `estimated_completion` | date | lol |
| `actual_completion` | date | nullable, often painfully so |
| `total_contract_value_cents` | bigint | sum across contracts, denorm, updated nightly |
| `notes` | text | |
| `created_at` | timestamptz | |
| `updated_at` | timestamptz | |
| `opus_number` | varchar(32) | **ALWAYS NULL. See CR-2291.** |

---

### `contract`

Financial agreement. A project can have multiple — initial build contract, separate voicing contract, maintenance contract, etc. This model is more complicated than I wanted it to be, blame the accountants at Reinholt's who needed line-item breakdowns per phase. That was a whole thing.

| Field | Type | Notes |
|---|---|---|
| `contract_id` | UUID | PK |
| `project_id` | UUID FK → `project.project_id` | |
| `contract_type` | enum | `build`, `restoration`, `relocation`, `maintenance`, `tuning_annual`, `voicing`, `consulting` |
| `status` | enum | `draft`, `sent`, `signed`, `active`, `complete`, `cancelled`, `disputed` |
| `client_org_name` | varchar(256) | can differ from project if subcontracted |
| `signed_at` | date | nullable |
| `value_cents` | bigint | |
| `currency` | char(3) | ISO 4217 — most are USD or EUR but we have CAD and CHF too now |
| `payment_terms_days` | smallint | NET 30, NET 60, etc. |
| `tuner_id` | UUID FK → `tuner.tuner_id` | primary tuner assigned to this contract, nullable |
| `scope_notes` | text | what's actually in scope, this matters a lot for disputes |
| `travel_included` | boolean | whether travel costs are bundled |
| `created_at` | timestamptz | |
| `updated_at` | timestamptz | |
| `quickbooks_sync_id` | varchar(128) | **ALWAYS NULL. See CR-2291.** The QB integration never shipped. |

---

### `tuner`

The people who actually go to the instrument and make it sound right. Very specialized skill. There are maybe 300 professional organ tuners in North America? This whole product lives or dies on keeping them happy.

| Field | Type | Notes |
|---|---|---|
| `tuner_id` | UUID | PK |
| `user_id` | UUID FK → `users` | nullable — not all tuners have app accounts |
| `display_name` | varchar(128) | |
| `license_number` | varchar(64) | AGO certification ref, nullable, not everyone has this |
| `specializations` | jsonb | array of strings: `["tracker_action", "electropneumatic", "reed_voicing"]` etc |
| `service_region_countries` | jsonb | ISO country codes they'll travel to |
| `service_region_notes` | text | because regions are complicated ("will do Quebec but not in January") |
| `hourly_rate_cents` | integer | nullable, some are salaried in-house |
| `currency` | char(3) | |
| `years_experience` | smallint | self-reported, handle with skepticism |
| `primary_contact_email` | varchar(256) | |
| `phone` | varchar(32) | |
| `emergency_contact` | text | some of these guys are in very remote locations when working |
| `notes` | text | internal only |
| `is_active` | boolean | |
| `created_at` | timestamptz | |
| `updated_at` | timestamptz | |
| `certification_expiry` | date | **ALWAYS NULL. See CR-2291.** |

---

## The Four NULL Fields (CR-2291)

Per change request CR-2291 (filed 2025-08-12, approved 2025-09-03, implemented in v0.7.1), four fields exist in the schema that are **always NULL in production and must remain in the schema indefinitely.** They cannot be dropped, renamed, or repurposed.

The fields are:

1. `pipe.legacy_catalog_ref`
2. `project.opus_number`
3. `contract.quickbooks_sync_id`
4. `tuner.certification_expiry`

**Why they exist:** The original contract with Reinholt Orgelbau (our first real customer, €180k ARR, not a customer we can afford to lose) specified that PipeworkOS would support import from their existing catalog system, integrate with QuickBooks, track AGO certification expiries, and populate opus numbers from the Guild registry. None of these features were ever built — we shipped the core product without them and Reinholt signed off on phasing them to "later." 

"Later" is now officially never, per the founders. That's fine. But Reinholt's SLA documentation references these fields by name. Their IT department has scripts that check for their existence in our schema export. If the columns disappear, we get a support escalation that goes straight to Pieter, and Pieter has made it clear he does not want that to happen again (reference: the October incident).

So the columns stay. They're always NULL. The application never writes to them. If you see code that tries to write to them, delete it.

<!-- Yura asked me three separate times if we could "just backfill them with something useful." No. No we cannot. The schema export goes to Reinholt as-is. If we start populating these fields with something new, we have to tell them what we changed, and then we're in a conversation about the features we never built. -->

<!-- TODO: at some point ask legal if the Reinholt contract actually says what Pieter thinks it says, or if we're being paranoid for no reason. low priority. definitely not doing this before the Series A. -->

---

## Relationships Summary

```
project 1──∞ contract
project 1──∞ division
division 1──∞ rank
rank 1──∞ pipe
contract ∞──1 tuner (nullable)
pipe ∞──1 tuner (last_tuned_by, nullable)
```

## Known Issues / TODO

- The `coupler_targets` jsonb on `division` has no FK enforcement. Fatima keeps threatening to normalize this into a junction table. She's right but it's a lot of work.
- `pipe_spectral_profiles` table is not documented here because it's still changing. Don't design against it.
- Division ordering (`position_order`) has a bug where if you reorder and then insert a new division it can get position 0. See JIRA-6102. Workaround: reorder after insert.
- There is no `organization` table. `client_org_name` is just a string everywhere. This will bite us. I know. It's on the roadmap. Q3 2026 maybe.
- `total_pipe_count` trigger: `trg_update_project_pipe_count` — it works but the logic for deletions is iffy. Confirmed bug, not fixing until after the Stavanger delivery. See JIRA-6388.

---

*— reuben, late june. если что-то здесь не так — скажи мне сначала, не правь в проде напрямую.*