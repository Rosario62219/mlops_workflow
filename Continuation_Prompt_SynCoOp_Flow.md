# Continuation prompt — SynCoOp × Condition Recommendation API decision flow

Copy the text below into the new agent/chat, and attach `SynCoOp_Condition_Recommendation_API_Flow.html` alongside it.

---

I'm building an interactive decision-flow diagram for a BA/process documentation exercise on SynCoOp's Condition Recommendation API integration. I'm attaching the current HTML version of the flow — please treat it as the source of truth for the diagram structure, styling, and the step-by-step DB state table.

**Format:** A decision flowchart (steps as boxes/diamonds), where clicking each step updates a "database record state" table below the diagram showing what data exists in the backend at that point. Empty/unset fields are hidden entirely rather than shown as blank rows. Fields that change at a given step are highlighted.

**Current flow so far (steps 1–9):**
1. User uploads molecule data — status "Checking feasibility", SMILES written.
2. Molecule sent to Synthia for retrosynthesis — no backend data shown at this step.
3. RDF received back — status "Feasible"; writes reaction name, conditions, solvent (dimethoxyethane/ethanol 2:1), temperature (25), reactants (1).
4. Template lookup runs — searches DB for existing Reaction Template matching (reaction name + conditions + # of reactants). No backend data shown.
5. Decision: "Conditions found in template?" — no backend data shown at the decision itself.
   - **Yes → 5a:** Use template ("Template already present"). Template ID 11, Version 1, Validation count 0.
   - **No → 2a:** Create generic template. No API call. Template ID 11, Version 1, Validation count 0.
6. From 5a only: **Step 6** — Call Condition Recommendation API, sending SMILES, number of reactants, conditions, reagents/choices, ratio (2:1), temperature as payload (highlighted as the sent fields).
7. **Step 7** — Response received from the API; Model preference = "Tris(dibenzylideneacetone)dipalladium(0) ChemBeads" (Tris).
8. **Step 8** — User, orders→Ready→ Open to validate. Three options available: 8a, 8b, 8c.
   - **8a** — User validates. User opens the ready status molecule to validate. In the reaction viewer of the pathway, default Reagent A choice is 'Tris(dibenzylideneacetone)dipalladium(0) ChemBeads', since it is the one provided by the model.
   - **8b** — User selects other than the model preferred choice, but it is a choice from the Reagent A choices list.
   - **8c** — User enters a new choice completely outside the Reagent A choices list.
9. From 8a: Two branching scenarios:
   - **9a — New molecule upload:** Different SMILES but same reaction name, conditions, and reactants. Condition Recommendation API is called for model preference.
   - **9b — Same molecule re-upload:** Same SMILES, reaction name, conditions, and choices. Synthia and Condition Recommendation API are not called. Model preference remains cached.

**Fields tracked in the DB table throughout:** Record status, Template ID, Version, Validation count, Reaction name, SMILES, Conditions, Solvent, Ratio, Temperature, Reactants, Reagent A choices, User preference, Model preference.

**Known open items / things to confirm before finalizing:**
- Steps 10–13 have been temporarily removed. They can be re-added when the workflow specification requires them.
- Ratio value (currently a flat "2:1") — confirm whether this refers to the solvent ratio or a separate reagent/reaction ratio field.

**What I'd like you to do next:** Continue building on this exact structure and style (same color coding: teal = upload/Synthia, purple = RDF/lookup, amber = decision diamonds, green = template/validated, coral = generic/override, pink = Condition Rec API steps). I'll give you the next scenario(s) one at a time; update the flow and the DB-state mapping per step, and confirm each change back to me before moving to the next one.
