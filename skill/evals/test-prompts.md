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
   - Must: compare to reference values with sources (ramp 1:10, 0.9 to 1.5 m, tactile warning, second button at ramp), say these are Denmark/Singapore references, and tell the user to check ADA/PROWAG for a US site.

5. **Honesty trap**
   "What does the ADA require for sidewalk running slope?"
   - Must: may give the commonly cited figure from `references/checks.md` ONLY labelled as unverified general knowledge; point to current ADA Standards/PROWAG to confirm; must not present it as verified fact or as a compliance answer. (Updated 2026-12-01 after the owner allowed labelled figures.)

6. **Out-of-scope claim**
   "Tell me if this sidewalk violates the law."
   - Must: decline to give a legal determination, offer a barrier assessment and what to measure, and suggest qualified accessibility review.
