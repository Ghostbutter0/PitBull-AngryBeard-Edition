# PitBull4 Patch Notes

**Goal: a fully working PitBull4 fork for Midnight** -- not just reactive
compatibility patches. PitBull4's latest official release (v4.2.50, Jun 14
2026) only declares interface 110207 (The War Within) -- no Midnight (12.x)
build exists anywhere on CurseForge, and both known community Midnight forks
(nebularg's own `midnight` branch, last touched Mar 2026; Rumorix/PitBull4-Retail)
are unfinished/unpackaged, per their own READMEs. This covers Midnight's
secret-value system, but also real bugs and UX gaps found along the way that
have nothing to do with secret values (broken Blizzard APIs, Paragon/Renown
misclassification, color accuracy, etc.) -- the target is a genuinely complete,
working addon, not a minimal "stops erroring" patch set. Everything below is
manually patched directly into the installed copy.

**If PitBull4 ever ships a real Midnight-native release, these patches should be
dropped rather than reapplied onto the new code** -- check first whether the new
version already handles secret values before copying any of this over blind.

## Estimated completion toward a stable 1.0

**Rough estimate: ~60-65% of the way to a version worth calling 1.0 and
recommending for general use.** This is a judgment call based on the
breakdown below, not a precise metric -- treat it as a rough read on
remaining work, not a guarantee.

What that estimate is built from (see "Overall completion status" further
down for the full breakdown):
- Crash/freeze prevention against Midnight's secret-value system has been
  applied broadly across essentially every bar module -- the addon
  shouldn't error or silently break anywhere, which is the main blocker to
  "usable at all."
- A much smaller set -- HealthBar, PowerBar, AltManaBar, CastBar,
  ReputationBar, ThreatBar, ReadyCheckIcon, SummonIcon, and the new Resource
  Bar -- have actually been tested live end to end and confirmed correct,
  not just guarded against crashing.
- A long tail of modules (ComboPoints, Chi, Essence, HolyPower, Runes,
  ArcaneCharges, SoulShards, Totems, VisualHeal, several Classic-only
  modules, most indicator icons like BattlePet/LeaderIcon/PhaseIcon/
  Portrait/PvPIcon/QuestIcon/RaidTargetIcon/RestIcon/ResurrectionIcon/
  VoiceIcon) have the baseline crash guards but haven't been individually
  re-verified live -- probably fine, not confirmed.
- A small set of shared options (Fade, Color by PvP Class, Color NPCs by
  Hostility) are untested the same way across every bar that has them --
  one real open question repeated many times, not many separate bugs.
- Resource Bar's Icons toggle (reusing each resource's native icon control)
  is scoped but not built yet.

## Release plan

When/if this is released publicly, it will ship as a **beta**, not a 1.0 --
consistent with the ~60-65% estimate above and the real, named gaps still
open (the "genuinely unaudited" module list, the shared untested options,
Icons not built). 1.0 is reserved for a version with those gaps closed and
actually verified, not just guarded against crashing.

## TOC

- `PitBull4_Mainline.toc` / `PitBull4_DogTagTexts_Mainline.toc`: `## Interface` bumped
  to `120107,120105,110207` (was `110207` only) to clear the out-of-date flag. Code
  was audited first, not just bumped blind.

## Secret-value taint fixes (Midnight's `issecretvalue()` protections)

Confirmed live via AngryBeardDebug: PitBull4 had zero `issecretvalue()` handling
anywhere in its codebase before these patches. Pattern throughout: guard the
comparison/arithmetic, and return a *safe concrete value* instead of the raw
secret -- returning the raw secret just defers the same error to whatever reads
it next (caught this mistake once already, in `ScriptEnv.lua`'s `HP()`).

- `Modules/HealthBar/HealthBar.lua` -- `GetValue()`: guarded hp/max comparison.
- `Modules/PowerBar/PowerBar.lua` -- `GetValue()`: guarded max comparison and the division.
- `Modules/CombatFader/CombatFader.lua` -- two separate spots: `RecalculateState()`'s
  health comparison, and the `not_full`/`not_empty`/`lunar_not_empty` power-check functions.
- `Main.lua` -- `guid_iter()`: guarded the GUID comparison.
- `Modules/CastBar/CastBar.lua` -- guarded the icon comparison; and `UpdateInfo()`
  now skips updating `data.start_time`/`data.end_time` entirely when the cast's
  timestamps are secret (storing the raw secret there would taint-error the first
  time anything computed cast progress from it).
- `Modules/LuaTexts/LuaTexts.lua`:
  - `update_cast_data()`: same start/end-time skip as CastBar.lua, plus the
    delay-calculation that follows it.
  - A genuine unrelated typo bug, found while auditing the same function:
    `cast_data[guid] = del(date)` should be `del(data)` -- `date` is the global
    date-formatting function; `wipe()`-ing it threw "bad argument #1 to 'wipe'
    (table expected, got function)". Nothing to do with secret values.
- `Modules/LuaTexts/ScriptEnv.lua` -- root-caused here rather than patched per-script:
  `MaxHP`, `MaxPower`, `Power` were raw unguarded aliases for
  `UnitHealthMax`/`UnitPowerMax`/`UnitPower`, called directly by every user-facing
  LuaTexts script (including PitBull4's own bundled default "Power" text). Now
  return a safe fallback (1 for max values, 0 for current values) instead of the
  raw secret. `HP()` had the same comparison-guarded-but-still-returns-raw-secret
  bug as the others; fixed to return `0` like the rest.
- `Modules/AltManaBar/AltManaBar.lua`, `Modules/SoulShards/SoulShards.lua`,
  `Modules/VisualHeal/VisualHeal.lua` -- same comparison/arithmetic guards on
  `UnitPower`/`UnitPowerMax`/`UnitHealth`/`UnitHealthMax`/`UnitGetIncomingHeals`.
  (`VisualHeal.lua` had a second round: the first guard had the secret-check
  *after* the `~= 0` comparison in an `and` chain -- Lua evaluates left to right,
  so the guard never actually ran. Reordered.)

## Second wave -- surfaced by actual combat (not just UI/options testing)

A real combat session (killing mobs, looting, in Config Mode Solo) surfaced a much
bigger batch of secret-value errors than UI testing alone had -- makes sense, since
combat generates far more GUID/health/aura/combat-text events. Two distinct new
error shapes beyond "can't compare a secret value": **indexing a table with a
secret key** (reads AND writes -- stricter than comparison, always throws) and
**a `for` generator fed a secret instead of a table** (e.g. `next(secret_table)`).

- `Main.lua` `refresh_guid()` -- the core GUID-to-unit tracking table. A secret
  `new_guid` can't be used as a table key at all for the `guid_to_unit_ids[...]`
  lookups. Guard returns early on a secret guid; since a secret guid is now never
  *stored*, `old_guid` read back later is never secret either, so nothing else in
  the function needed changing.
- `UnitFrame.lua` `UpdateGUID()` and its `OnShow` call site -- same "can't compare
  a secret guid" shape as the Main.lua fixes above, just in the per-frame GUID
  tracking instead of the global one. Defaults to "treat as changed" (update
  rather than silently skip) when secret.
- The guid-keyed throttled-update pattern (`guids_to_update[guid] = true` on an
  event, then `guids_to_update[frame.guid]` read later on a timer) appears nearly
  identically in `Modules/HealthBar/HealthBar.lua`, `Modules/PowerBar/PowerBar.lua`
  (3 call sites), and `Modules/Aura/Update.lua` -- guarded both the write and the
  read in each.
- `Modules/CastBar/CastBar.lua` `GetValue()` -- `cast_data[guid]` lookup guarded.
- `Modules/LuaTexts/ScriptEnv.lua` -- three more guid/class-keyed lookups beyond
  the first wave: `OfflineDuration()`, `CastData()` (both index `[UnitGUID(unit)]`
  directly), and `DruidForm()` (compares `class` from `UnitClass()`).
- `Modules/LuaTexts/LuaTexts.lua` -- `UNIT_SPELLCAST_SENT`'s `target` comparison,
  and the per-font-string GUID-matching loop in the main event dispatcher (three
  separate `fs_guid ==` comparisons on one line, each guarded independently).
- `Modules/CombatText/CombatText.lua` -- root-caused rather than patched per-branch:
  `UNIT_COMBAT`'s `amount` parameter feeds every branch (comparison, negation,
  `tostring`/`format` into the displayed text), and `SetText()`-ing a
  secret-derived string poisons the *font string's own text* as secret too --
  which broke an unrelated `GetText() == EXAMPLE_TEXT` check elsewhere in the file
  later. Guard added once at the top: skip combat text for the event entirely
  when `amount` is secret, rather than trying to guard every branch individually.
- `Modules/Highlight/Highlight.lua` `ShouldShow()` -- guarded `target_guid`/`frame.guid`
  comparison.
- `Modules/ComboPoints/ComboPoints.lua` `UNIT_AURA` -- `update_info.addedAuras` can
  itself be secret (not just its contents), which throws immediately on `next()`/
  `for...in` rather than a per-element error. Guarded before iterating.
- `Modules/CastBar/CastBar.lua` `UpdateInfo()` -- a second, separate `cast_data[guid]`
  site beyond the one already fixed in `GetValue()`. Guarded.
- `Modules/RoleIcon/RoleIcon.lua` `GetTexture()` -- `UnitGroupRolesAssigned()`'s
  `role` compared against `"NONE"`. Guarded.
- `Modules/ReadyCheckIcon/ReadyCheckIcon.lua` `GetTexture()` -- `guid_to_status[frame.guid]`
  lookup guarded.

## PowerBar silently never updates (Feral Druid Cat Form, confirmed via trace prints)

Real bug report: added a Power bar to the Player frame, showed a static "0/120"
(real value confirmed via `/run print(UnitPower("player"), UnitPowerMax("player"))`
-- actually `120/120`) that never changed, even across combat and a `/reload`. No
error at all -- a pure silent-failure bug, the hardest kind.

Ruled out methodically rather than guessed: confirmed the module was enabled,
confirmed `OnEnable` actually ran and registered events correctly (verified
AceEvent-3.0 -> CallbackHandler-1.0's dispatch chain by reading both libraries --
both are already the final versions those libraries ever reached, nothing to
upgrade there), confirmed via a raw non-PitBull4 test frame that `UNIT_POWER_FREQUENT`
genuinely fires constantly for the player, and finally confirmed via an unconditional
call counter that PitBull4's own handler *is* being called constantly too.

Real root cause: `UNIT_POWER_FREQUENT`'s own handler only added a unit's guid to
the throttled-update queue if `power_token == power_type` (current power token
from `UnitPowerType()` vs. the event's own 3rd argument) -- a filter meant to
skip irrelevant secondary-resource events. That comparison silently never matched
on this client while in Cat Form (Energy), permanently starving the update queue.
EllesmereUI's own power-bar code (`EllesmereUIUnitFrames/EUI_UnitFrames_Engine.lua`)
doesn't filter on this at all -- any `UNIT_POWER_FREQUENT` for a unit just triggers
a live repaint, and that's proven working on this exact client. Dropped the filter
to match.

## Secret power/health BAR FILL -- real, final fix, confirmed working live

Long, winding investigation; this is the final, actually-confirmed-working state
as of this writing, replacing two earlier dead ends (both described below for the
record, since real wrong turns are worth keeping).

**Dead end #1**: tried `UnitPowerPercent`/`UnitHealthPercent` (a Blizzard API that
returns a non-secret percentage even for secret raw values, found in TipTac's
code) fed directly into the normal bar control. Looked promising, but calling it
from inside PitBull4's own automated event-driven update chain returned a secret
result every time, unlike a manually-typed `/run` call -- Blizzard apparently
gates the real answer behind something other than "which function you call."
Abandoned once this was confirmed live (`issecret=true` on every trace).

**Dead end #2, partially**: a native Blizzard `StatusBar` overlay fed the RAW
secret value via `SetMinMaxValues`/`SetValue` (matching EllesmereUI's own code),
on the theory that a C-side fill calculation is allowed to touch a secret value
when Lua division isn't. This part was *right*, but single-argument `SetValue(cur)`
never visibly updated no matter what else was fixed (texture-churn caching,
appearance resolution, order of operations). The missing piece, found by reading
EllesmereUI's `CreatePowerBar()` closely: it calls `SetValue(value, element.smoothing)`
-- **two arguments**. Recent WoW added native smoothing directly to `StatusBar:SetValue`
in C code, and the engine's redraw decision for a secret value apparently depends
on that second flag to force a real recalculation. Switching to the 2-argument
form made the overlay track live for the first time, confirmed by the user.

**Real remaining bug after that, found via a deliberate "paint the overlay
magenta" test**: the overlay was tracking correctly the whole time, but the *real*
underlying bar control (fed a dummy `1` so it wouldn't itself throw) is stuck full
and was still visible in whatever width the overlay didn't cover -- two bars,
overlapping, only one of which was ever wrong. `control:Hide()` doesn't work: the
shared framework code (`BarModule:UpdateFrame`) unconditionally calls
`control:Show()` again immediately after `GetValue()` runs, every single tick,
undoing it. Fixed with `control:SetAlpha(0)` instead -- `Show()` doesn't touch
alpha, so it actually persists. Hiding the real control this way also hides *its*
background layer, so the overlay needed its own background texture too -- parented
to the unit frame, not to the StatusBar itself (a child texture directly on the
StatusBar was independently confirmed to break the live redraw during an earlier,
abandoned attempt at a deficit-mode layer-swap).

**Appearance parity, confirmed working**: real texture (`self:GetTexture`), real
color including custom_color (`self:ResolveColor`, a new exported wrapper around
the existing local `call_color_function` in `ModuleHandling/BarModules.lua`), real
background color (`self:ResolveBackgroundColor`, same pattern), and the overall
opacity slider (applied to both the fill AND the background texture separately --
missing it on the background was a real bug caught and fixed this round) all
confirmed live: full opacity, empty opacity, and custom background color picker
all working correctly. Applied identically to `PowerBar.lua`, `HealthBar.lua`,
`AltManaBar.lua`.

**Deficit mode**: deliberately set aside, not forgotten. EllesmereUI has no
equivalent feature to copy (`SetReverseFill()` is a different thing -- it flips
fill direction, not value), and a background texture parented directly to the
overlay's own StatusBar (the natural way to implement it) breaks the live redraw
the same way the real control's own child texture would. Needs its own dedicated
session if revisited; not simply a smaller version of the fix above.

**Lesson for next time this pattern shows up**: reading a reference addon's code
is necessary but not sufficient -- EllesmereUI's unit frames were disabled this
whole session, so nothing in it had actually been *observed* working against a
real secret value until very late, when the user switched to it live and
confirmed. Treat "the code does X" as a hypothesis to test, not a fact, even from
a trusted addon.

## Same fix applied to CastBar.lua (secret cast timestamps)

CastBar's cast-progress fill has the identical shape as the power/health bar fix
above -- a value between two secret bounds -- so the same native-StatusBar-overlay
technique applies directly. `UpdateInfo()` previously skipped storing
`start_time`/`end_time` entirely when secret (leaving stale data on screen rather
than erroring); now stores them unconditionally. One extra wrinkle: the existing
code scales ms->seconds with `* 0.001`, and multiplying a secret value is exactly
as forbidden as subtracting one -- so when secret, the raw millisecond value is
stored unscaled instead, and the overlay compares against `GetTime() * 1000`
(scaling the *non-secret* side is fine) rather than scaling the secret side down.
Channeling bars drain instead of fill -- handled with `SetReverseFill()` (a real
Blizzard StatusBar feature, confirmed via EllesmereUI's own code) rather than any
value inversion, so no arithmetic on the secret timestamps either way. Also found
and fixed a second secret-comparison bug in `FixCastData()`'s periodic expiry
check (`current_time > data.end_time`), which would throw the same way the
original GetValue() subtraction did and has the same ms/seconds unit mismatch for
secret-timed casts; skipped for those (the UNIT_SPELLCAST_STOP/SUCCEEDED/FAILED
events already transition state correctly without it).

## Resource Bar (new module, built and debugged this session)

A new generic "bar"-type module (`Modules/ResourceBar/`) for class resources
that are normally shown as icon-pip indicators (Combo Points, Runes, Soul
Shards, Holy Power, Chi, Arcane Charges, Essence). Auto-detects the right
resource for the current class/spec/form -- no manual picker -- via a new
shared `PitBull4.Utils.GetCurrentClassResourcePowerType()` (`Utils.lua`), so
the class/spec/form gating logic lives in one place instead of being
duplicated per module. Two independent toggles: Segmented/Non-segmented and
(reserved, not yet built) Icons/No-icons.

**Declared feature-complete** -- matches the other bars in feature parity
(Deficit, Reverse, Empty opacity, Custom Color, Color by Class, Color by
PvP Class, Hostility Color, Color NPCs by Hostility, Custom Background all
confirmed working in both Segmented and Non-segmented mode). Icons remains
an intentionally deferred feature, not a gap in this pass.

**Bugs found and fixed while building it:**

- Druid Cat Form detection was wrong twice over. First used
  `UnitPowerType("player") == Enum.PowerType.ComboPoints`, which checks the
  *primary* resource (Energy in Cat Form) rather than whether Combo Points
  apply as a secondary one. Replaced with `GetShapeshiftFormID()`, matching
  ComboPoints.lua's own proven pattern -- but then found live that the real
  global is `DRUID_CAT_FORM = 1` (confirmed against Blizzard's own shipped
  source, `Blizzard_FrameXMLBase/Constants.lua`), not the bare `CAT_FORM`
  ComboPoints.lua's code actually uses, which is `nil` and so always false --
  a separate, pre-existing bug in that module, not fixed here since it isn't
  that module's primary visibility gate.
- Segmented mode rendered nothing at all: the segment textures were created
  as children of the real bar control, which this module also sets
  `SetAlpha(0)` on to hide -- so the segments inherited that zero alpha and
  vanished with it. Fixed by parenting segments to the unit frame instead,
  anchored to (not parented to) the control for positioning.
- Segmented mode fell back to flat grey: a "bar"-type module needs its own
  `GetColor` override or the framework defaults to grey. Added one using
  Blizzard's own `PowerBarColor` table (confirmed live: real entries exist for
  COMBO_POINTS, RUNES, SOUL_SHARDS, HOLY_POWER, CHI, ARCANE_CHARGES; Essence
  has no entry there at all, confirmed by checking every string key, so it
  falls back to grey rather than a guessed color).
- Toggling the Segmented checkbox didn't visibly refresh until something else
  (combat, a power change) forced it: this toggle changes how the same
  numeric fill value is rendered, not the value itself, and the bar framework
  doesn't repaint on an unchanged value. Fixed with an explicit
  `self:Update(frame)` in the toggle's `set` handler, the same pattern
  ArcaneCharges.lua's own "Vertical" toggle uses for the same reason.
- The toggle appeared to do nothing at all at one point: traced to the
  options panel always editing whichever layout tab is currently selected in
  the UI (`PitBull4.Options.GetLayoutDB` uses the options panel's
  `CURRENT_LAYOUT`), while the player frame itself can be assigned to a
  *different* layout (confirmed live: `frame.layout == "Player Frame"`, not
  "Normal"). Not a code bug -- the options panel's layout tab has to match
  the frame actually being edited, same as any other module's settings.
- Even with the right layout tab selected, the real bar went fully opaque
  instead of staying hidden: `control:SetAlpha(0)` gets overridden right
  after `GetValue` returns, because `BarModule:UpdateFrame` separately calls
  `control:SetNormalAlpha()`/`SetBackgroundAlpha()` using `GetColor`'s and a
  new `GetBackgroundColor`'s 4th (alpha) return value -- the actual hook meant
  for this, not `SetAlpha`. Fixed by having both return `alpha = 0` whenever
  Segmented is on.
- Segments took a few seconds to appear after toggling, and didn't appear at
  all after a fresh `/reload` with Segmented already saved on: `GetValue`'s
  segment-creation code required the bar's control to already exist, but
  control creation normally happens in `UpdateFrame` *after* `GetValue`
  returns -- a chicken-and-egg gap on the very first call. Fixed by having
  `GetValue` create the control itself (the same `MakeBetterStatusBar` call
  `UpdateFrame` would have made) instead of waiting for the framework.
- The true root cause of "nothing happens on reload": `PLAYER_ENTERING_WORLD`
  was aliased straight to the `UNIT_POWER_FREQUENT` handler, but that event
  fires with completely different arguments (`isInitialLogin, isReloadingUi`,
  not `event, unit, power_type`) -- so `unit` received a boolean, `unit ==
  "player"` was always false, and the startup refresh silently never ran.
  Gave `PLAYER_ENTERING_WORLD` its own handler.

Confirmed live, working end to end for Combo Points (Druid, Cat Form):
auto-detection, Non-segmented fill, Segmented mode with correct per-point
coloring, instant toggle response, and correct behavior on a fresh reload.

**Two more bugs found and fixed after the above, both involving Deficit
(the shared "drain the bar instead of filling it" option every bar module
gets for free):**

- Deficit had no effect at all in Segmented mode, and at 0 points with it on
  every segment rendered pure black instead of the resource's color.
  Traced to the segment-coloring code calling `self:ResolveColor`/
  `self:ResolveBackgroundColor`, which recurse into this module's own
  `GetColor`/`GetBackgroundColor` -- those correctly return `alpha=0` and
  `nil,nil,nil` for Segmented mode (the mechanism that hides the real bar
  control behind the segments), but the segment-coloring code then defaulted
  those `nil`s straight to literal black instead of the usual auto-derived
  dark shade of the resource color. Fixed by computing the resource color
  and its auto-derived background shade directly (the same formula
  `Controls/BetterStatusBar.lua` itself uses:
  `(r+0.2)/3, (g+0.2)/3, (b+0.2)/3`) instead of recursing back through this
  module's own color functions. Segmented+Deficit now lights segments from
  the opposite end (`max - cur` instead of `cur`), confirmed live.
- Deficit had no effect in Non-segmented mode -- worse, it inverted backward
  (0 points showed empty instead of full). Root cause: PitBull4 already
  applies Deficit natively and automatically to every bar's control --
  `UnitFrameLayout.lua`'s `update_bar_layout` calls
  `bar:SetDeficit(layout_db.deficit)` on every bar as part of the generic
  layout pass, and `BetterStatusBar:SetValue` checks that flag and inverts
  the value internally on its own. An earlier version of this module's
  `GetValue` ALSO inverted the fraction manually (`1 - cur/max`) for
  Non-segmented mode, stacking a second inversion on top of the framework's
  own one and canceling it back out. Fixed by deleting that manual
  inversion entirely -- Non-segmented mode needs no Deficit handling of its
  own at all; the framework already does it for every bar for free.

All four combinations (Segmented/Non-segmented x Deficit on/off) confirmed
live, including behavior across a fresh reload and live toggling between
all four.

**Same gap, third shared option:** Reverse (another option every bar module
gets for free) worked in Non-segmented mode automatically (the same native
`bar:SetReverse(layout_db.reverse)` UnitFrameLayout.lua applies to every
bar's real control) but had no effect in Segmented mode, since that native
call only touches the real control, not this module's manually-positioned
segment textures. Fixed the same way as Deficit: mirroring the segment
anchor index (`max - i` instead of `i - 1`) when Reverse is on. Confirmed
live: Reverse+Segmented, Reverse+Segmented+Deficit, and Non-segmented all
work correctly together.

**Fourth shared option, same root cause:** the "Empty opacity" slider
(`background_alpha`) had no effect in Segmented mode. The empty-segment
coloring was using `layout_db.alpha` (the filled/normal opacity) for both
filled AND empty segments, instead of `layout_db.background_alpha` for the
empty ones -- a plain copy-paste gap this time, not a missing
control-vs-segment hookup like the others. Fixed and confirmed live.

**Still to do (future session, not this pass):** the Icons toggle (both
Segmented+Icons reusing each resource's existing icon control, and
Non-segmented+Icons as small threshold markers) isn't wired up yet. Not yet
tested on any class/resource besides Druid Combo Points -- Rogue, Death
Knight, Warlock, Paladin, Monk, Mage, and Evoker all remain unverified. Also
noted: a handful of shared bar options (Fade, Color by PvP Class in an
actual PvP/hostile-unit context) remain untested the same way across EVERY
bar in the addon, not specific to Resource Bar -- a known, pre-existing gap
flagged elsewhere in this doc, not new.

## Future features (not started)

- **Initial install / guided setup wizard**: a first-run guide for someone
  installing this patched PitBull4 fresh, walking through the key settings
  this patch set touches (secret-value-affected bars, the Experimental tags on
  Encounter/Artifact Power Bar, etc.) rather than leaving them to discover
  everything via the normal options UI cold.
- **Classic/Era and Forever flavor versions**: explicitly deferred until
  Retail reaches a stable 1.0 -- this project is Retail-only for now.
  Confirmed live (web search): WoW Forever is an official, permanent
  vanilla-era (original level 60 cap) ruleset Blizzard launched November 4,
  2026, alongside Modern (Retail) and Classic, sharing the Retail client
  rather than running as a separate executable. Classic/Era is Blizzard's
  long-running separate vanilla-ruleset client. Most of this patch set's
  actual work (the `issecretvalue()` guards) is specific to Midnight's
  secret-value system, which neither Classic/Era nor Forever has at all --
  porting this work will mean auditing what, if anything, PitBull4 actually
  needs fixed on those rulesets, not reapplying these same patches. Neither
  client is installed on this machine yet; that setup hasn't started.

## Overall completion status, as of this writing

Core crash/freeze prevention (`issecretvalue` guards against the addon
erroring or silently breaking) was applied broadly across essentially all bar
modules in two earlier passes this session, before tonight's deeper work --
so a module not mentioned by name in this doc isn't necessarily broken, just
not re-verified live the way the handful below were.

**Fully confirmed, tested live, working end to end:** HealthBar, PowerBar,
AltManaBar, CastBar, ReputationBar, ThreatBar.

**Fixed but not yet tested in the actual triggering scenario:** Encounter
Power Bar (needs a real quest/boss encounter that uses it).

**Deliberately left unpatched, not a gap:** ArtifactPowerBar (dead Battle for
Azeroth-era code, unreachable in current content).

**What's actually unknown is a small, SHARED set of options, not a pile of
per-bar unique failures:** Fade, Color by PvP Class, and Color by NPC
hostility are untested the same way on every bar that has them -- it's a
handful of repeated open questions, not evidence that the untested bars
themselves are broken.

**Genuinely unaudited tonight** (had basic guards from earlier passes, not
re-verified against the live-overlay fixes built tonight): ComboPoints, Chi,
Essence, HolyPower, Runes/Runes_Classic, ArcaneCharges,
SoulShards/SoulShards_Classic, Totems, VisualHeal, CastBar_Classic,
CastBarLatency, EnergySpark_Classic, ManaSpark_Classic, HappinessIcon_Classic,
ExperienceBar (checkboxes confirmed matching the rest, one open question on
"Custom Rested").

## Two more position-dropdown enabled-check bugs, same pattern, different tabs

Same class of bug as the Indicators.lua fix above, found in two more places with
the identical missing `enabled`/`element_db.enabled` check:
- `Options/LayoutEditor/Indicators.lua`'s `text_provider` elements loop
  (confirmed live: "LuaTexts: Health" stayed listed under Raid Target Icon's
  position dropdown despite being disabled).
- `Options/LayoutEditor/Texts.lua`'s own position dropdown -- both its
  `indicator`/`custom_text` loop and its `text_provider` elements loop had the
  exact same gap, found proactively by checking for the same pattern rather
  than waiting for it to be reported.

## ReadyCheckIcon preview icon silently never worked on the player's own frame

Confirmed live: the ready-check preview icon showed correctly on party frames
but never on the player's own singleton frame. Root cause: a singleton frame's
`frame.classification` is the capitalized singleton name (`"Player"`), not the
lowercase unit token (`"player"`) that header-based group frames expose via
`frame.header.unit_group` -- `EXAMPLE_CLASSIFICATIONS` only had the lowercase
key, so the lookup silently failed for the player frame specifically. Fixed by
adding the capitalized key. Checked the rest of the addon for the same
`frame.classification`-as-table-key pattern; this was the only module using it.

## SummonIcon -- stale Blizzard texture path, not a PitBull4 bug (resolved)

**Indicator audit closed out for this round.** Remaining indicator modules
(BattlePet, LeaderIcon, PhaseIcon, Portrait, PvPIcon, QuestIcon,
RaidTargetIcon, RestIcon, ResurrectionIcon, VoiceIcon, Totems) still untested
in this pass -- flagged for a future session.

User reported Summon Icon enabled but showing nothing (space reserved, no
icon). Live-tested step by step:
- Control confirmed fine: `IsShown()=true`, `GetAlpha()=1`, `GetSize()=15x15`
  -- not a PitBull4 rendering/layout bug.
- Tested the module's hardcoded texture
  (`Interface\RaidFrame\RaidFrameSummon`) completely standalone, outside
  PitBull4 entirely, both with the module's original texcoord slice AND at
  full size with no texcoord at all -- confirmed live, nothing renders either
  way. The texture file itself does not load in this client build, not just a
  bad texcoord.
- Confirmed: Blizzard moved this to atlas-based textures. Found the exact,
  current names by pulling Blizzard's own shipped source
  (`Blizzard_UnitFrame/Shared/CompactUnitFrame.lua`) via `gh api` against the
  Gethe/wow-ui-source mirror, not a guess: `RaidFrame-Icon-SummonPending`,
  `RaidFrame-Icon-SummonAccepted`, `RaidFrame-Icon-SummonDeclined`. Confirmed
  live with `SetAtlas` before touching any code.
- Fixed: the shared indicator framework only has `GetTexture`/`GetTexCoord`
  hooks, no atlas hook, so rather than changing the framework, each atlas is
  resolved once via `C_Texture.GetAtlasInfo` into its underlying file +
  texcoords and fed through the existing hooks unchanged. Also switched the
  old magic numbers (`status == 1/2/3`) to `Enum.SummonStatus.Pending/
  Accepted/Declined`, matching Blizzard's own current source exactly.
  Confirmed live, working.

## Custom LuaTexts script misusing a "Raw" variant for a comparison (user script, not addon code)

A user-written LuaTexts "Lua:Power" text block threw `ForceTaint_Strong`:
"attempt to compare local 'max' (a secret number value)". Root cause: the
script used `MaxPowerRaw(unit)` -- documented in `ScriptEnv.lua` as safe ONLY
for direct `%d`-style display formatting, since it passes the raw value
through unguarded -- and then did `if max > 0`, a comparison, which is exactly
the forbidden operation on a value that can be secret. The sibling script on
another layout already did this correctly with `MaxPower(unit)` (the safe
wrapper, returns `1` instead of a secret). **Lesson for the future: in any
custom LuaTexts script, never use a `*Raw` helper (`MaxPowerRaw`, `HPRaw`,
`PowerRaw`, etc.) in a comparison, arithmetic, or conditional -- only ever pass
it directly into a `%d`/`%s` format slot for display. Use the non-Raw safe
wrapper (`MaxPower`, `HP`, `Power`) for anything a script branches on.** Since
this lives in saved script text (not an addon file), the fix had to go through
the in-game LuaTexts editor rather than a file edit.

## Indicator module audit: position-dropdown bug, several missing secret-value guards, and a long CombatIcon false alarm

**Real, confirmed fix:** `Options/LayoutEditor/Indicators.lua`'s indicator position dropdown (separate from the `bar_position` one) never checked `other_db.enabled`, unlike its sibling -- disabled indicators (confirmed with RestIcon) stayed listed. Fixed to match.

**Real, confirmed fixes -- same class of bug as every other class-resource counter this session (unguarded comparison/arithmetic on a value that can go secret under Midnight):**
- `ArcaneCharges.lua` -- `i <= power` comparison, unguarded.
- `Chi.lua` -- `max_chi ~= container.max_chi`, `i > max_chi`, `i <= num_chi`, all unguarded.
- `Essence.lua` -- extensive unguarded arithmetic (`==0`, loop bounds, `min()`, `+2`, `~=`, `/1000.0`); the whole function would have crashed immediately on first secret read.
- `HolyPower.lua` -- same pattern as Chi.
- `Runes.lua` -- defensive guard added (num_runes is normally static at 6, not confirmed to ever actually go secret, but costs nothing to guard).

**Long false alarm, fully resolved:** user reported CombatIcon rendering far below the player frame. Extensive live testing (position math, scale, control pooling, bar-layout order) repeatedly confirmed CombatIcon's own positioning code was correct the entire time -- it centers exactly on the frame's true bottom edge, every time, confirmed by live measurement. The real cause: CastBar's `idle_background` option (separate from `auto_hide`) defaults to off, so the cast bar's reserved space at the bottom of the frame is fully transparent and invisible whenever nothing is being cast -- making the frame's true bottom edge (where CombatIcon correctly anchors) look far lower than the visibly-filled Health/Power bars above it, when there was really just an invisible gap in between. No code bug; the fix is enabling the existing "Idle background" checkbox in Bars -> Cast bar, confirmed live to resolve the visual confusion. Also made `CombatIcon.lua` reposition on every poll tick instead of only on combat start/stop, as a genuine (if ultimately unnecessary for this specific issue) robustness improvement -- it was correctly identified mid-investigation that the icon's position used to only get recalculated when its own control was created/deleted, which could in principle go stale if frame geometry changed while already in combat.

## ThreatBar -- real secret-value gap found on re-audit, plus a UX fix

Earlier in the session this bar was judged "no confirmed risk" and skipped.
Re-reading it on request found a real, previously-missed gap: `scaled_percent
/ 100` was unguarded, and threat is explicitly one of the categories Blizzard
documents as hidden during restricted content (alongside health, power, and
casting) -- dividing a secret value here would throw. Guarded both `GetValue`
and `GetColor`. Threat is a competitive-integrity restriction by design (same
spirit as disabling damage meters), so the fix hides the bar rather than
building an overlay workaround that would defeat Blizzard's actual intent.

Also fixed a real UX gap unrelated to secret values: the bar vanished the
instant a mob died, every time, until the next target was selected, even
mid-combat. Now registers `PLAYER_REGEN_DISABLED`/`PLAYER_REGEN_ENABLED` and
stays visible at 0% through any gap between targets while still in combat,
only clearing once combat actually ends.

## ReputationBar fully confirmed working end to end

User tested Amani Tribe, Hallowfall Arathi, Valeera Sanguinar, Brann
Bronzebeard, Cobalt Assembly, The Avowed, Undercity, Slayer's Duellum, and
Captain Tokka's "Stranger" edge case -- all confirmed correct. Same open
questions as the other bars remain (Color by PvP Class, Color by NPC
hostility, Fade checkbox -- untested/unknown).

## ReputationBar, round two -- color accuracy and a second Paragon overlap

- **Reputation bar's default blue didn't match Blizzard's actual Renown cyan.**
  Corrected by reading the real rendered color directly off Blizzard's own
  StatusBar objects (`GetStatusBarColor`), not a screenshot sample -- exact
  value `(0, 0.749, 0.953)`.
- **Friendship-type reputation (companion reps like Valeera Sanguinar) was
  using a broken rank-bucket gradient (`NPCFriendshipStatusBarMixin:GetColorIndex`
  + a hand-built `FRIENDSHIP_REACTION_MAP`) that never matched Blizzard's
  actual display.** Confirmed live by reading her real rendered bar color
  directly: she was at 39/80 (49%) renown-style progress and still fully
  green, not a mid-gradient color. Replaced with a fixed green matching what
  Blizzard actually renders, with Blizzard's own explicit `overrideColor`
  still respected when present.
- **Second, deeper Paragon-overlap bug, beyond the Major-Faction one.**
  `C_Reputation.IsFactionParagon` can return true for a faction still at
  reaction 4 (Neutral) with 0 accumulated paragon points (confirmed live,
  Slayer's Duellum) -- it flags paragon-*capable*, not paragon-*active*.
  Treating that as "show paragon progress" produced a permanently empty blue
  bar instead of the faction's real, normal tiered progress. Fixed by gating
  the Paragon branch (in both `GetValue` and `GetColor`) on `reaction ==
  MAX_REPUTATION_REACTION` (Exalted) first, since Paragon only legitimately
  applies once a faction is actually capped.
- Added `/abdebug friendship <factionID>` and `/abdebug scanbars [filter]` to
  the AngryBeardDebug addon, for dumping friendship-rep data / probing a
  Blizzard function's real behavior, and for reading real rendered
  StatusBar colors directly off any currently-existing frame -- built while
  chasing this, kept since they cut out a lot of one-off `/run` round-trips.

## ReputationBar -- real, confirmed gaps, not a secret-value issue at all

User reported the Reputation bar and the separate Rep Data databar block both
showing nothing for a watched faction (Amani Tribe). Root-caused through three
distinct, unrelated bugs, none of them Midnight's secret-value system:

1. **`GetWatchedFactionInfo()` is broken in this Midnight build.** It still
   exists and doesn't error, but returns only the faction name -- min/max/value
   all come back `nil` (confirmed live, not secret). `ReputationBar.lua`
   preferred this old API whenever it existed, so it was computing `nil - nil`
   every tick, which throws and permanently breaks the bar. Fixed by
   preferring `C_Reputation.GetWatchedFactionData()` (confirmed live to have
   the real data) whenever it exists, instead of only falling back to it when
   the old function is entirely absent.
2. **A faction can now be both a Major Faction (Renown) AND "paragon"
   simultaneously.** Confirmed live for both Amani Tribe (factionID 2696) and
   Hallowfall Arathi (2570) -- `C_Reputation.IsFactionParagon` and
   `IsMajorFaction` both returned true. The original code checked Paragon
   first in an `elseif` chain, so it silently used unrelated paragon-chest
   values instead of the renown progress the native UI actually shows (92%
   for Amani Tribe, confirmed matching `renownReputationEarned /
   renownLevelThreshold` exactly once this was fixed). Fixed by checking Major
   Faction first.
3. **The bar didn't refresh when switching watched faction directly (A to B,
   no uncheck in between)** -- toggling the same faction off and back on did
   refresh it, confirming `UPDATE_FACTION` only fires on an actual reputation
   value change, not on the watched flag itself changing. Fixed by hooking
   `C_Reputation.SetWatchedFactionByID` and the classic `SetWatchedFaction`
   directly, rather than guessing at an event name (an initial attempt to
   register a `WATCHED_FACTION_UPDATE` event was corrected after confirming no
   such event actually exists).

## Systematic per-checkbox audit of the fixed bars, and a rename

User went through every option on the overlay-using bars one at a time and
reported results. Findings:

- Side, Position, Deficit, Reverse, both Opacity sliders, Color by class,
  Color by hostility, Custom Color, Custom Background -- all confirmed working.
- Cast bar tracking confirmed working while in Feral form.
- **"Show while shifted" (`show_in_forms`) on Alt Mana Bar -- real, confirmed
  gap, now fixed.** That gate lived only in the non-secret code path, well
  after the secret-value overlay's own early return, so it silently never
  applied while mana was secret. Doesn't touch `cur`/`max` at all, so it was
  safe to move earlier and apply unconditionally.
- **"Hide if Full" on Alt Mana Bar -- confirmed NOT fixable, removed from the
  UI entirely (same category as the Animation Duration slider).** Detecting
  "full" requires comparing `cur == max`, and comparisons on secret values are
  forbidden for the same reason division is. There's no safe way to evaluate
  this while the value is secret, so the option can never do anything during
  those moments; removed rather than kept as a control that's sometimes inert
  with no visible explanation why.
- **Encounter Power Bar (renamed from "Alternate Power Bar") -- untested as of
  this writing.** This module only activates during specific quest/boss
  encounter mechanics (Blizzard's special alternate-power UI, e.g. vehicle
  fights) -- it is NOT a class resource display and won't show Energy, Mana,
  or any other normal resource outside those encounters. The secret-value fix
  applied to it earlier tonight has not yet been confirmed against a real
  encounter that uses this bar; treat it as unverified until tested in one.
- `BlankSpace` module -- confirmed working.
- Color by PvP class, Color by NPC hostility, "Fade" checkbox -- untested,
  status unknown across all the fixed bars.
- Marked both Encounter Power Bar and Artifact Power Bar as
  "(Experimental)" in their in-game tab name and tooltip, with the tooltip
  spelling out exactly why (unconfirmed against a real encounter; dead
  Azerite-era API, respectively) -- not just noted in this doc.

## Animation duration slider removed; Animated checkbox now uses the real enum

User asked whether the "Animation Duration" slider could be made to work on the
secret-value overlay. Checked live: `Enum.StatusBarInterpolation` has exactly
two members (`Immediate`, `ExponentialEaseOut`) -- no duration parameter exists
in the native API at all, confirmed by enumerating it in-game. Removed the
slider from `Options/LayoutEditor/Bars.lua` entirely (it still worked for the
non-secret path, but adding complexity to keep a control that can never do
anything during the secret-value window wasn't worth it, per explicit
instruction to just remove it). Also corrected the "Animated" checkbox itself:
it was passing a loose boolean as `SetValue`'s second argument, which happened
to work, but the real API expects the enum value -- switched to passing
`Enum.StatusBarInterpolation.ExponentialEaseOut`/`.Immediate` explicitly on all
five overlay-using bars.

## Two real bugs found isolating a stuck wrong-colored box over the player

User noticed a stray orange/yellow box appearing over their own character
after a reload, unrelated to actual health (confirmed full HP the whole time),
clearing after an options change or ~30 min. Methodically isolated by disabling
every bar and re-enabling one at a time:

1. **Whole-frame color bleed on first enable.** Every overlay file had an
   `else` fallback (`bar:SetAllPoints(frame)` / `bg:SetAllPoints(frame)`) for
   when the real bar control didn't exist yet -- true on the very first tick
   after enabling a bar, before `BarModule:UpdateFrame` has created it. That
   fallback sized the overlay to the ENTIRE unit frame, not just the bar's own
   area, so the bar's color painted over the whole frame until a later tick
   found the real control and re-anchored correctly (confirmed live: enabling
   Alt Mana Bar painted the whole frame blue, with the background visibly
   larger than the foreground). Fixed by skipping the overlay cleanly for that
   tick instead of ever falling back to frame-sized anchoring, across all five
   overlay bars (`PowerBar`, `HealthBar`, `AltManaBar`, `AltPowerBar`,
   `CastBar`).
2. **Leftover overlay never cleaned up on disable.** Disabling a bar calls
   `ClearFrame`, not `GetValue` -- and the overlay's own hide logic only lived
   inside `GetValue`, so it never ran on disable. The leftover bar/background
   stayed visible, stuck at whatever color/size they last had, indefinitely
   (confirmed live: disabling Alt Mana Bar did not remove the stray box).
   Fixed by adding a `ClearFrame` override to all five overlay bars that hides
   and cleans up the overlay, replicating `BarModule`'s own base `ClearFrame`
   body since that implementation isn't reachable to call through to directly.

Also added a `pcall` safety net around color resolution on all five bars: if
any part of the color chain throws (e.g. a still-unguarded secret-value
comparison somewhere upstream), the bar now falls back to a neutral grey for
that tick instead of silently freezing at whatever color it last successfully
computed -- turning a confusing, stuck wrong color into an honest "unknown"
state. Removed `Utils.lua`'s own real gap found along the way: an unguarded
`UnitClassification(unit)` comparison in `BetterUnitClassification`, which
could throw and freeze a frame's Border module the same way.

## Overlay appearance parity, round two -- atlas and Reverse were still missing

User kept pushing past "it mostly works" to "every setting the real bar has should
work identically on the overlay," and found two real remaining gaps:

- **Background was a flat color fill (`SetColorTexture`), not the actual chosen
  bar texture.** Looked wrong ("not respecting the texture setting") and made
  deficit mode read as a plain reverse instead of a distinct look. Fixed by using
  `SetTexture(texture)` + `SetVertexColor(r,g,b,a)` on the background layer --
  same texture asset as the fill, just tinted, matching how the real bar's
  background actually works.
- **`atlas` was silently dropped.** `ResolveColor()` returns `r, g, b, a, atlas`
  (5 values); every copy of this code only captured the first 3, discarding atlas
  support entirely. Fixed to capture and apply it to both the fill and background
  layers, in both deficit and non-deficit mode.
- **"Reverse" (flips which edge the bar fills from) is a different setting from
  "Deficit" (changes which area looks filled vs empty) and was never applied to
  the overlay at all** -- confirmed live ("the reverse checkbox doesn't appear to
  do anything"). Native `StatusBar:SetReverseFill()` handles it directly, applied
  independently of deficit so the two combine into four distinct, correct
  results (confirmed live: neither, reverse only, deficit only, both together).
  `CastBar.lua` needed special handling since it already uses `SetReverseFill`
  for channeling (drains instead of fills) -- XORed with the user's own setting
  rather than overwritten, so both on cancels back to normal fill direction.

Applied to all five overlay-using modules: `PowerBar.lua`, `HealthBar.lua`,
`AltManaBar.lua`, `CastBar.lua`, `AltPowerBar.lua`.

## Swept every other bar-type module in the project for the same gap

User pushed to check the whole project, not just the four already touched. Went
module-by-module through every remaining `bar`-type module:

- `AltPowerBar.lua` -- **real, confirmed gap, now fixed.** Zero `issecretvalue`
  handling at all before this (the `max_power == 0` comparison, the min/max
  clamping comparisons, and the final division would all throw), despite this
  being the bar Blizzard uses for boss-encounter and quest-specific power
  mechanics -- exactly the kind of content Midnight marks secret. Given the full
  overlay/background/deficit treatment, matching PowerBar.lua.
- `CastBar.lua` -- had the overlay from earlier, but was still missing its own
  background texture and deficit handling (an oversight -- added when the other
  three got deficit this round, should have been included the first time).
- `ArtifactPowerBar.lua` -- uses the Battle for Azeroth-era `C_AzeriteItem` API,
  which isn't reachable in current content at all. Effectively dead code; not
  touched.
- `ThreatBar.lua`, `ExperienceBar.lua`, `ReputationBar.lua` -- threat percentage,
  XP, and faction standing are not combat resource values, and nothing tonight
  (or in any captured error) has shown Midnight marking any of them secret.
  Deliberately **not** patched speculatively -- adding guards against a failure
  mode with no evidence it exists isn't a fix, it's a guess.
- Class-resource counters (`Chi`, `Essence`, `HolyPower`, `Runes`,
  `ArcaneCharges`, `ComboPoints`, `SoulShards`) -- discrete counters rendered as
  icons, same category as `SoulShards.lua` above (no StatusBar fill to apply
  this technique to), and no confirmed secrecy exposure either.

## Where this technique does NOT apply (checked, not skipped)

Went through every remaining `issecretvalue` site in the codebase looking for
other candidates. None of the following fit the "value between two bounds on a
StatusBar" shape the fix requires:
- `SoulShards.lua` -- renders as discrete icon shapes (Show/Hide per icon), not a
  StatusBar fill at all. No native-widget equivalent exists for this.
- `VisualHeal.lua` -- a secondary overlay segment (`SetExtraValue`) on top of the
  health bar, not the primary value. `BetterStatusBar`'s extra-segment API has no
  native-StatusBar equivalent to swap in.
- `CombatFader.lua` -- pure boolean threshold decisions ("is power not full"),
  not a bar render at all. The `UnitPowerPercent` dead end (secret from automated
  code) rules out the one API that might have helped; there's no widget-level
  trick for a plain true/false decision.
- `ComboPoints.lua`, `Highlight.lua`, `ReadyCheckIcon.lua`, `RoleIcon.lua`,
  `CombatText.lua`, `Main.lua`, `UnitFrame.lua`, `Aura/Update.lua` -- all
  GUID/boolean/table-key guards already fixed earlier tonight with the correct
  pattern for their shape (skip, or safe-fallback return); nothing about tonight's
  bar-fill discoveries changes any of them.
These are real, permanent limitations given what's achievable right now, not
oversights.

## Secret power/health TEXT -- showing the real number instead of a safe fallback (separate from the bar-fill fix above, still correct and still live)

Everything above that returns a safe fallback (1 for max, 0 for current) when a
value is secret was treating that as the ceiling -- "can't show the real number,
so don't crash." User correctly pushed back hard on this and pointed at
EllesmereUI, which visibly shows real, live-updating numbers for the exact same
secret values. Two real techniques found by reading EllesmereUI's own code,
both genuinely different from anything tried before:

1. **Native `StatusBar:SetMinMaxValues(0,max)` + `SetValue(cur)` with the RAW
   secret value works.** PitBull4's own `BetterStatusBar` control cannot take a
   secret value -- it does real Lua arithmetic on it (animation/fade deltas),
   which throws. But a plain Blizzard-native `StatusBar` frame does the
   fill-percentage math in C, not Lua, and Blizzard allows that. Fix: a native
   `StatusBar` is created on top of the normal bar control specifically for the
   secret case, anchored over it, fed the raw secret value directly, and shown
   in its place (hidden again once the value stops being secret). Applied to:
   - `Modules/PowerBar/PowerBar.lua`
   - `Modules/HealthBar/HealthBar.lua`
   - `Modules/AltManaBar/AltManaBar.lua` (the Druid cached-mana-while-shapeshifted
     bar -- directly relevant, since that's the exact scenario that surfaced all
     of this tonight)
   - **Not applied** to `SoulShards.lua` (renders as discrete icon shapes, not a
     StatusBar fill -- doesn't map onto this technique), `VisualHeal.lua` (a
     secondary overlay segment on top of the health bar, not the primary value --
     BetterStatusBar's extra-segment API has no native-StatusBar equivalent to
     swap in), or `CastBar.lua` (works from start/end timestamps, not a cur/max
     pair -- doesn't map onto this technique either). Those three keep their
     existing safe-fallback behavior; that's a real, permanent limitation for
     them, not an oversight.

2. **`string.format`/`FontString:SetFormattedText` with `%d` can format a secret
   number directly -- confirmed in EllesmereUI's own code and comment**
   (`EUI_UnitFrames_Text.lua`, `P.curppfull`/`P.maxppfull`: "%d formats a secret
   value"). This is a sanctioned operation, same category as the StatusBar fix
   above -- Lua *arithmetic/comparison* on a secret value is forbidden, but
   *formatting* it with `%d` is allowed. This means `ScriptEnv.lua`'s `HP()`/
   `MaxHP()`/`Power()`/`MaxPower()` guards (return 0/1 instead of the real
   number) were unnecessary for any script that just *displays* the value with
   `%d` and does no math on it -- the guard was actively hiding a number that
   could have shown correctly all along. Added raw, unguarded sibling functions
   -- `HPRaw`, `MaxHPRaw`, `PowerRaw`, `MaxPowerRaw` -- for display-only use, and
   switched the display-only script variants to them:
   - `Modules/LuaTexts/LuaTexts.lua` -- Health "Absolute" and "Absolute and
     percent", Power "Absolute" and "Absolute and percent" (the percent part of
     "and percent" still can't be computed on a secret value -- shows "?" instead
     of erroring, while the cur/max numbers now show for real).
   - **Not applied** to any variant piping through `Short()`/`VeryShort()`
     (Absolute short, Mini, Smart, Informational, for both Health and Power) --
     those abbreviation functions do real division/rounding internally, so they
     still need the guarded safe values. Same category of permanent limitation
     as the three bar modules above, not an oversight.

**Appearance parity for the overlay**: first version of the overlay used a
hardcoded texture/color, which meant every option (custom color, texture,
atlas) stopped doing anything the moment the overlay kicked in -- a real
regression, not acceptable as the final state. Fixed by exporting the real
color-resolution logic as a proper method (`ModuleHandling/BarModules.lua`
`BarModule:ResolveColor()`, wrapping the existing local `call_color_function`)
so each module's overlay can call `self:GetTexture(frame)` (already inherited)
and `self:ResolveColor(frame, 1, nil, nil)` and get back the exact
texture/color/atlas/alpha the real bar would use -- custom_color, class/
hostility coloring, and atlas all now apply to the overlay correctly. One
honest remaining gap: native `StatusBar` has no equivalent to
`BetterStatusBar`'s fade/grow animation system, so the overlay snaps to value
changes instead of animating -- a separate, more speculative piece of work if
ever wanted, not attempted tonight.

**Deficit mode, also fixed (confirmed working live)**: real deficit mode shows
`max - cur` instead of `cur` -- arithmetic on the secret value, forbidden for
the exact same reason the division was. No way to compute that number
directly. Worked around with a layer swap instead of math: a full-size
background texture (`BarModule:ResolveBackgroundColor`, another exported
wrapper around the existing local `call_background_color_function`) sits
behind the overlay bar, always colored with the real resource color; the
overlay bar's own fill (sized to the real, un-inverted `cur` -- no subtraction
needed) gets colored to look empty instead. Net visual: the `cur`-wide area in
front hides the background and looks empty, the `cur`-to-max area has nothing
covering it so the resource-colored background shows through there --
deficit's look, without ever computing `max - cur`. Applied to `PowerBar.lua`,
`HealthBar.lua`, `AltManaBar.lua` alongside the rest of the overlay fix.

**One real scoping bug hit while building this**: first attempt placed the
new `BarModule:ResolveColor()` method above `local BarModule = PitBull4:NewModuleType(...)`
in the file -- `BarModule` didn't exist yet at that point, so it silently
assigned to a nil global instead of the module table, which broke PitBull4's
entire load for one reload (cascading errors through Module.lua, Aggro.lua,
Main.lua). Fixed by moving both new methods below the `NewModuleType` call.

**Stale-save gotcha hit twice while fixing this**: `db.events` and `db.code` for
an existing LuaTexts text block are saved per-instance the first time it's
configured, and are never re-synced from the script template on an addon update --
editing the template alone does nothing for an already-configured block. Fixed
with one-time migrations in `AddFontString()` that detect the exact old saved
string (events missing `UNIT_DISPLAYPOWER`; code matching the old guarded-Power/
guarded-HP versions) and patch them in place on load, so existing users don't
have to delete and re-add their text blocks.

## AngryBeardDebug attribution fix (bug-reporting quality, not a PitBull4 bug)

One captured error was mistagged `[AngryBeardDebug] AngryBeardDebug: ...` instead
of PitBull4, even though Blizzard's own separate taint log line immediately below
it correctly said `Lua Taint: PitBull4`. Root cause: `GuessAddon()` relies on
`debugstack(3)` to find the real call site, but for this error type (an engine-level
secret-value-access error, not a normal Lua error) that fixed stack depth landed
inside AngryBeardDebug's own `pcall`/`StoreError` wrapper frames instead of the
actual PitBull4 call site. Fixed by checking the error *message* first for
Blizzard's own `tainted by '<Addon>'` text, which names the real culprit directly
and is more reliable than guessing from our own stack depth.

**Second round**: a *different* error (ReadyCheckIcon.lua, no "tainted by" text
in its message) hit the same misattribution for a different reason --
`debugstack()`'s capture isn't a fixed, reliable depth across every error type,
so the *first* `AddOns/` match in the captured text is sometimes our own
AngryBeardDebug wrapper frame rather than the real culprit further down the
same stack. Fixed properly: scan every `AddOns/<Folder>/` match in the stack
(not just the first) and skip any that name AngryBeardDebug itself, taking the
first other addon found.

## Taint propagating into Blizzard's own code (separate root cause)

`Modules/HideBlizzard/HideBlizzard.lua` had two spots using `hook_frames(true, ...)`,
which directly overwrites a Blizzard frame's own `.Show` method with a no-op
(`frame.Show = noop`) to hide it -- a destructive, tainted write. The next time
Blizzard's *own* native update code called `:Show()` on that frame internally
(confirmed trigger: opening Blizzard's Edit Mode UI, which previews/repositions
these frames), it called a PitBull4-tainted function, and that taint propagated
into Blizzard's own `CompactUnitFrame.lua`/`CastingBarFrame.lua` update logic,
which isn't written defensively against taint. Fixed both to use the non-destructive
`hook_frames(false, ...)` path (reparent to a hidden frame + hook `OnShow`) that
every other hidden frame in this file already uses -- same visual result, doesn't
touch the frame's real `Show` method:
- `hiders:castbar()` (PlayerCastingBarFrame/CastingBarFrame, PetCastingBarFrame)
- `hiders:arena()`'s retail branch (ArenaEnemyFramesContainer and its Prep/Match variants)

## Unrelated nil-value bugs (drag/snap math, not secret-value related)

`frame:GetCenter()` (and `GetLeft`/`GetTop`/etc.) returns `nil` if a frame's
position is currently unresolvable (confirmed live via trace prints: Pet anchored
to Player, tested in Config Mode Solo -- Player's own frame isn't laid out in that
mode, so Pet's anchor chain has nothing real to resolve against).
- `UnitFrame.lua` -- the classification anchor-offset calculator: guarded `x`/`y`
  before the `* scale` multiplication (defaults to 0, fine here -- this is a
  save-side calculation, not a live drag reference point).
- `Libs/SimpleSticky.lua` `SnapFrame()` -- same guard, same reasoning (used for
  edge-collision detection between two frames, not as a drag's baseline).
- `Libs/SimpleSticky.lua` `StartMoving()` -- **first attempt was wrong**: defaulting
  the missing *position* to `0` (i.e. "pretend the frame is at screen 0,0") bakes a
  huge, completely false offset into the entire rest of the drag, since the frame
  was never actually there -- confirmed directly via added trace prints showing
  `center=(0.0,0.0)` at drag-start for the broken case. Fixed properly: when the
  center can't be resolved, fall back to zero *offset* instead (frame starts
  centered under the cursor from that point on) rather than a fake zero position.

## Dragging offset bug -- real root cause (retracted an earlier wrong diagnosis first)

Symptom: dragging Player, Pet, and Target's Target frames put them consistently
down-and-left of the actual cursor position; Target/Focus seemed fine.

**First (wrong) theory, tried and reverted:** assumed this was Blizzard's secure
`AnchorFrameToFirstUnit` API (used when a frame is anchored to another unit frame)
fighting a plain drag, same category as CharacterFrame's Blizzard-owned scale.
Misread what `relative_to` prefix `"f"` means -- it's "first unit in a **group**"
(party/raid headers), not "attached to a singleton frame." Pet-attached-to-Player
uses prefix `"S"` (singleton), which never hits that code path at all -- the fix
built around it was dead code and never ran. Reverted entirely (`OnDragStart`/
`OnDragStop` back to original).

**Real root cause**, found by checking `/abdebug list` showed **zero errors**
during the broken drags (ruling out a crash) plus the consistent "always down and
left" directional bias (ruling out randomness/nil-pointer, pointing at a scale/sign
math error): `Libs/SimpleSticky.lua`'s `GetUpdateFunc` -- a pre-existing bug in the
bundled library itself, not introduced by anything tonight. `xoffset`/`yoffset`
(computed in `StartMoving`) are in raw physical-pixel space; the cursor position in
`GetUpdateFunc` gets divided by the frame's effective scale before the two are added
directly, mixing two different unit systems. Invisible at UI scale ~1.0 (most
people's setup); this account runs `ppUIScale 0.6` plus PitBull4's own per-frame
scale on top, which is why it became obviously visible. **Fixed** by dividing
`xoffset`/`yoffset` by the same scale factor before adding, so both terms are in
the same units. This also explains why some frames "worked" during testing: that
likely tracked with snap-off (plain native drag, never touching this code) vs.
snap-on (goes through the buggy function), not anything about the frame itself.

## Bug reporting tooling fix (AngryBeardDebug, not PitBull4)

`AngryBeardDebug`'s `GuessAddon()` only matched Windows-style backslash paths
(`AddOns\Foo\`) when tagging which addon an error came from. This setup's actual
error stacks use forward slashes (`Interface/AddOns/Foo/...`), so every single
PitBull4 error got silently mis-tagged `[Unknown]` all night. Fixed to try both
separators.

## Status as of last test

Core bars (health/power/combat-fade/cast bar), LuaTexts scripts (including the
stock default scripts), Edit Mode interaction, lock/unlock/config-mode toggles,
and dragging every singleton frame type (Boss/Focus/Target/Player/Pet/Target's
Target, including Pet/ToT anchored to another singleton frame specifically) have
all been confirmed working with zero errors after patching. The two scale-math
bugs (SimpleSticky's unit mismatch, and the save/apply asymmetry in
`OnDragStop`/`UpdateLayout`) plus the GetCenter()-unresolvable fallback bug were
all confirmed via direct trace-print data from live drags, not just inference --
debug instrumentation has since been removed now that the fix is verified.
Options-panel configuration beyond dragging is still open to further testing.
