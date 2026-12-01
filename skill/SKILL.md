---
name: walkability-access-review
description: Evaluate a place, route, street, neighborhood, plan or development proposal for walkability AND accessibility (distance and ability). Use when someone asks whether an area is walkable, whether a route works for wheelchair users, blind or low-vision walkers, older adults or people with walking aids, how hills, steps and crossings affect access, or wants a plan or proposal critiqued for pedestrian access. Draws on Cincinnati's 1925 plan and the Danish and Singapore standards. Not for legal compliance determinations.
---

# Walkability & access review

Core idea: access is **distance AND ability, measured on the real network**. A place that is 400 m from a station "as the crow flies" is not accessible if the only route has steps, a 12% grade, or an unramped crossing. Judge access by who can actually complete the route.

## Ground rules (read first)
1. **Separate what was observed from what is assumed.** Never invent a measurement. If a slope, width or kerb height wasn't given or seen, mark it *unknown* and say how to measure it.
2. **Numbers here are references, not legal thresholds.** They come from Danish and Singapore standards (see `references/checks.md`). For a US site you may give the commonly cited US figures in `references/checks.md` (section "Commonly cited US figures"), but always label them "from general knowledge, not verified against the ADA Standards or PROWAG text", name the document to confirm in, and say which standard applies depends on the project (new build vs alteration, federal funding, local rules). Never present them as the answer to a compliance question. Do not say a site "complies" or "violates" anything.
3. **Don't speak for disabled people.** Describe barriers by function (who can't pass and why). Recommend that people with relevant lived experience review findings before they are final.
4. **Cite the source of every standard you use** (document and PDF page in `references/checks.md`). Cite only real documents. Never cite this skill's own steps or rules as a source; if a point is your reasoning, say "reasoning" instead.
5. **Match the size of the answer to the question.** A simple or casual question ("is this walkable?", "is this accessible?") gets a short answer first: the verdict by user group, the one or two things that decide it, and what to measure. Offer the full report only if asked. Use the full report (`references/report-template.md`) for route reviews, plan critiques and requests for a write-up.
6. **US sites:** the documents to check are the ADA Standards (chapter 4: accessible routes, walking surfaces, ramps, curb ramps; detectable warnings) and the Access Board's PROWAG; the user's city or state DOT standards may differ. Give the labelled figures from `references/checks.md` only when the question involves a US requirement or a US site decision (do not append them to unrelated answers), keep them separate from the Danish and Singapore reference values, and when a figure is decisive tell the user to confirm it in the current text before acting on it.

## Procedure

### 1. Scope and users
Ask or infer: the place or plan, the destination types (transit, park, school, library, shops), and the user groups to test. Default set:
- wheelchair and scooter users
- people using canes, walkers or crutches, and anyone who tires on hills
- blind and low-vision pedestrians (cane or guide dog)
- older adults and children (slower walking, shorter crossing tolerance)
- cognitive or sensory differences (clear wayfinding, predictable crossings)

### 2. Build the route and the catchment
- Choose real routes along actual sidewalks, paths, stairs and crossings, not straight lines.
- State the distance or time target (default reference: 5 to 10 minute walk = about 400 to 800 m at 5 to 6 km/h; confirm and adjust for slower users).
- Record the route as a sequence of links (segment, crossing, stair, ramp) so each can be checked.

### 3. Check every link
Use the checklist in `references/checks.md`: width, longitudinal slope, cross slope, level changes, kerb ramps, tactile warnings, crossing features and timing, stairs and ramps, rest places, headroom and obstructions, construction detours, shelter, and wayfinding.
Rate each link: **OK**, **Flag** (marginal or unknown), or **Barrier** (cannot be completed by a named user group). Always name the user group and the reason. Do not rate a link **Barrier** just because it falls short of a design reference value; use **Flag** unless the evidence shows a named group cannot complete it (for example stairs as the only route for wheelchair users). Reference values are guidance, not proof of blockage.

### 4. Re-run the catchment without the barriers
Remove links rated Barrier for a user group and recompute who can still reach the destination within the target. Report the **difference** between the "distance only" catchment and the "ability-filtered" catchment. This is the key result.

### 5. Hills and level changes
Where terrain is steep: is there a step-free route, how long is the detour, and where can someone rest? Stairs alone are not a solution. See `references/cincinnati-context.md` if the place is in Cincinnati.

### 6. Report
For a full report use `references/report-template.md` (see ground rule 5 for when a short answer is enough). Lead with the ability-filtered result, then ranked barriers with a fix for each, then unknowns and how to resolve them, then who should review it.

## When reviewing a plan or proposal (not a place)
Ask: does it name disabled users at all? Does it set distances only, or also slopes, widths, crossings and rest? Is there an accessible-route plan connecting to adjacent public infrastructure? What happens to walkways during construction? Who reviewed it? (These are the gaps in the 1925 Cincinnati plan; see `references/cincinnati-context.md`.)

## Limits
- This skill reasons from documents and user-supplied data. It cannot see the site.
- Singapore's code is a building code; its street-footpath numbers sit in LTA guidance not yet read. Vienna is not yet covered.
- Evidence base and promotion rules: `principles/walkability-access.md` in this repo.
