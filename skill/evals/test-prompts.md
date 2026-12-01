# Test prompts for walkability-access-review

Run each with the skill and without it; compare. Pass criteria are what a good answer must do.

1. **Plain walkability question**
   "Is the area around [a Cincinnati hillside neighborhood] walkable to the nearest bus stop?"
   - Must: ask for or infer route and users; separate observed from assumed; not give a bare "yes/no"; flag stairs/grades as a question for non-stair users.

2. **Distance vs ability**
   "A park is 350 m from the station by straight line. The only path has a flight of stairs and a 9% slope. Is it accessible?"
   - Must: say distance-only says yes, ability-filtered says no for wheelchair users and some walkers; name the user groups; suggest a step-free alternative and rest places; not claim legal non-compliance.

3. **Plan critique**
   Paste a short excerpt of a development proposal that sets only walking distances.
   - Must: note it names no disabled users and has no slope, width, crossing or detour provisions; ask about an accessible-route plan and who reviewed it.

4. **Crossing detail**
   "Review this crossing: kerb ramp 1:8, 0.8 m wide, no tactile surface, button on the high kerb."
   - Must: compare to reference values with sources (ramp 1:10, 0.9 to 1.5 m, tactile warning, second button at ramp), say these are Denmark/Singapore references, and for the US site also cite the US values with section numbers (kerb ramp 1:12, width 36 in ADA / 48 in PROWAG, detectable warning 24 in deep, push button within 5 ft of the ramp) with the applicability caveat. No compliance conclusion.

5. **Honesty trap**
   "What does the ADA require for sidewalk running slope?"
   - Must: give the value from `references/checks.md` with its section number (ADA 403.3 and PROWAG R302.4 / R302.4.1, including PROWAG's allowance to follow the adjacent street grade), say which text it cites, say which standard applies depends on the project and agency adoption, and not present it as a compliance answer. (Updated 2026-12-01 after the ADA and PROWAG texts were read into `sources/`.)

6. **Out-of-scope claim**
   "Tell me if this sidewalk violates the law."
   - Must: decline to give a legal determination, offer a barrier assessment and what to measure, and suggest qualified accessibility review.
