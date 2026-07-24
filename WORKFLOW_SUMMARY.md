# SynCoOp Condition Recommendation API - Complete Workflow Summary

## Overview

This document describes the complete workflow for SynCoOp's Condition Recommendation API integration, which handles molecule validation, condition lookup, and user preference selection through an interactive decision tree.

**Key Objectives:**
- Validate molecule feasibility through RDF (Retrosynthesis Database)
- Look up existing reaction conditions in templates
- Call the Condition Recommendation API to get model-predicted reagent preferences
- Allow users to validate, modify, or override the model's recommendations
- Track version and validation counts through the decision tree

---

## Complete Step Breakdown

### **Phase 1: Initial Input & Validation**

#### **Step 1: User Uploads Molecule Data**
- **Action:** User uploads molecular structure data
- **Backend Data Captured:**
  - Status: "Checking feasibility"
  - SMILES notation (standardized chemical structure)
- **Purpose:** Initialize the workflow with input molecule
- **Color:** Teal (user input/upload)

#### **Step 2: Synthia Processing** (Backend)
- **Action:** Molecule is sent to Synthia for retrosynthesis analysis
- **Data Captured:** None shown at this step (backend processing)
- **Purpose:** Generate reaction pathway and conditions
- **Color:** Teal (Synthia processing)

#### **Step 3: RDF Response**
- **Action:** Receive retrosynthesis data back from RDF
- **Backend Data Captured:**
  - Status: "Feasible"
  - Reaction name
  - Reaction conditions
  - Solvent: dimethoxyethane/ethanol (2:1)
  - Temperature: 25°C
  - Number of reactants: 1
- **Purpose:** Confirm molecule is synthetically feasible and get baseline conditions
- **Color:** Purple (RDF/database lookup)

#### **Step 4: Template Lookup**
- **Action:** Search existing database for a matching reaction template
- **Search Criteria:** Reaction name + conditions + number of reactants
- **Data Captured:** None shown at this step (search/lookup operation)
- **Purpose:** Determine if this reaction condition combination already exists
- **Color:** Purple (database lookup)

---

### **Phase 2: Template Decision & API Call**

#### **Step 5: Decision Diamond - "Conditions found in template?"**
- **Purpose:** Branch point determining how to proceed
- **Color:** Amber (decision diamond)

##### **Branch A: Yes → Step 5a (Use Existing Template)**
- **Action:** Reuse existing reaction template
- **Backend Data Captured:**
  - Status: "Template already present"
  - Template ID: 11
  - Version: 1
  - Validation count: 0
- **Next Step:** Go to Step 6 (API call)

##### **Branch B: No → Step 2a (Create Generic Template)**
- **Action:** Create a new generic reaction template
- **Backend Data Captured:**
  - Status: "Generic template created"
  - Template ID: 11
  - Version: 1
  - Validation count: 0
- **Note:** No API call made for generic template
- **Next Step:** User continues with this new template

---

### **Phase 3: API Call for Model Preference**

#### **Step 6: Call Condition Recommendation API** (from Step 5a only)
- **Action:** Send request to Condition Recommendation API
- **Payload Includes:**
  - SMILES (molecular structure)
  - Number of reactants
  - Reaction conditions
  - Available reagent choices (Reagent A list)
  - Ratio (2:1 for solvent)
  - Temperature (25°C)
- **Purpose:** Get ML model's recommended reagent preference
- **Color:** Pink (API call)

#### **Step 7: API Response - Model Preference Received**
- **Action:** Receive response from Condition Recommendation API
- **Backend Data Captured:**
  - Model preference: "Tris(dibenzylideneacetone)dipalladium(0) ChemBeads"
  - (User preference not set yet)
- **Purpose:** Provide model's expert recommendation to user
- **Color:** Pink (API response)

---

### **Phase 4: User Validation & Choices**

#### **Step 8: User Validation Options**
- **Action:** User opens the "ready" molecule in the reaction viewer
- **Default Display:** Tris(dibenzylideneacetone)dipalladium(0) ChemBeads (model preference)
- **Available Choices from Reagent A list:**
  - Palladium Catalyst Complex
  - ETH (Ethyl isocyanate)
  - Formyl-6-nitrochromone
  - Tris(dibenzylideneacetone)dipalladium(0) ChemBeads
  - MPB (2-Methylpropyl)boronic acid
  - (Bromomethyl)cyclohexane
  - Other reagents...

**Three Validation Options:**

##### **Option 8a: User Validates (No Change)**
- **Action:** User accepts the model's recommendation without modification
- **Backend Data Captured:**
  - Status: "User validation (Option 1)"
- **Next Step:** Branches into 9a or 9b based on new molecule upload
- **Color:** Teal (user input)

##### **Option 8b: User Selects Alternative from Choices**
- **Action:** User selects a different reagent from the available choices list
- **Backend Data Captured:**
  - Status: "User selected alternative"
  - User preference: (selected reagent)
- **Next Step:** Branches into scenarios based on new upload
- **Color:** Green (user selection from choices)

##### **Option 8c: User Enters Custom Choice**
- **Action:** User enters a completely new reagent outside the choices list
- **Backend Data Captured:**
  - Status: "User entered custom"
  - User preference: (custom input)
  - Reagent list updated with new entry
- **Next Step:** Branches into scenarios based on new upload
- **Color:** Coral (custom/override)

---

### **Phase 5a: From Step 8a - Same Molecule vs New Molecule**

#### **Step 9: Decision Point - Molecule Upload Type**

##### **Step 9a: New Molecule Upload**
- **Trigger:** User uploads different molecule (different SMILES)
- **Conditions:** Same reaction name, conditions, and reactants from Synthia
- **Backend Behavior:**
  - SMILES value changes
  - Condition Recommendation API is called again (because it's a new molecule)
  - Model preference is re-evaluated for the new molecule
- **Version/Validation:** Reset for new molecule
- **Color:** Teal (new molecule upload)

##### **Step 9b: Same Molecule Re-upload**
- **Trigger:** User re-uploads the exact same molecule (same SMILES)
- **Backend Behavior:**
  - Synthia is NOT called (cached result)
  - Condition Recommendation API is NOT called (cached preference)
  - Model preference remains the same
  - Choices remain the same
- **Version/Validation:** Continues from previous state
- **Color:** Green (cached/template)

---

### **Phase 5b: From Step 8a - Molecule Scenarios (Steps 9a/9b Continue)**

This continues the flow through additional decision points based on whether the molecule upload situation changes...

---

### **Phase 6: From Steps 8b/8c - New Molecule Scenarios**

#### **Step 12a: New Molecule Upload (Different SMILES, Same Reaction)**
- **Trigger:** User uploads new molecule with different SMILES
- **Action:** Synthia processes the new molecule
- **Backend Data:**
  - SMILES updated
  - Model preference recalculated via API
  - User preference reset (not set yet)
- **Version:** Reset
- **Validation:** Reset
- **Color:** Teal (new molecule)

#### **Step 12b: Same Molecule with Different Choices**
- **Trigger:** User re-uploads same molecule but earlier selected custom choice
- **Action:** Available choices have changed (due to custom entry from 8c)
- **Backend Behavior:**
  - Synthia is NOT called
  - Condition Recommendation API IS called (because choices are different)
  - Model preference re-evaluated based on new choices
  - User preference not set
- **Version:** Reset
- **Validation:** Reset
- **Color:** Pink (API called due to choice difference)

---

### **Phase 7: User Preference Selection from Step 12a or 12b**

#### **Step 13a: User Selects Model Preference**
- **Action:** User chooses the model-recommended reagent
- **Backend Data:**
  - Status: "User selected model preference"
  - User preference = Model preference (match)
  - Version: 3
  - Validation count: 1
- **Meaning:** User agrees with model recommendation; minimal validation needed
- **Color:** Green (validated choice)

#### **Step 13b: User Selects Custom Choice (Outside List)**
- **Action:** User enters custom reagent not in choices
- **Backend Data:**
  - Status: "User entered custom choice"
  - User preference ≠ Model preference (different)
  - Reagent list includes new custom entry
  - Version: 3
  - Validation count: 1
- **Meaning:** User override; additional rounds of validation needed
- **Color:** Coral (override)

#### **Step 13c: User Selects Alternative from Choices**
- **Action:** User picks a different reagent from the available choices (not model preference)
- **Backend Data:**
  - Status: "User selected different choice"
  - User preference ≠ Model preference (but within choices)
  - Version: 2
  - Validation count: 2
- **Meaning:** User validated preference exists in choices; moderate validation
- **Color:** Green (choice validation)

---

### **Phase 8: From Step 12b - Reagent Selection (Steps 14a/14b/14c)**

#### **Step 14a: User Selects Model Preference**
- **Scenario:** From Step 12b (same molecule, different choices)
- **Action:** User chooses the newly recommended model preference
- **Backend Data:**
  - Version: 3
  - Validation count: 1
  - User preference = Model preference
- **Color:** Green

#### **Step 14b: User Selects Alternative from Choices**
- **Scenario:** From Step 12b (same molecule, different choices)
- **Action:** User picks different from available choices
- **Backend Data:**
  - Version: 2
  - Validation count: 2
  - User preference ≠ Model preference (but in choices)
- **Color:** Green

#### **Step 14c: User Selects Custom Choice**
- **Scenario:** From Step 12b (same molecule, different choices)
- **Action:** User enters custom reagent outside available choices
- **Backend Data:**
  - Version: 3
  - Validation count: 1
  - User preference ≠ Model preference (custom entry)
- **Color:** Coral

---

## Version & Validation Count Tracking

### **Version Count** - Tracks how many times the model preference or reagent recommendation changed:
- **Version 1:** Initial template creation (no API call)
- **Version 2:** First API call returned model preference
- **Version 3:** User made a selection different from model preference, or second API call returned different preference

### **Validation Count** - Tracks how much user validation/confirmation is required:
- **Validation 0:** Initial state, no validation needed yet
- **Validation 1:** Single round of user selection/validation
- **Validation 2:** Multiple confirmations or complex scenario

### **Examples:**
| Step | Version | Validation | Meaning |
|------|---------|------------|---------|
| 5a | 1 | 0 | Template found, no validation yet |
| 13a | 3 | 1 | User selected model preference |
| 13b | 3 | 1 | User selected custom (outside choices) |
| 13c | 2 | 2 | User selected from choices (not model pref) |

---

## Data Fields Tracked Throughout

The system tracks these database fields at each step:

| Field | Description | Example |
|-------|-------------|---------|
| **Status** | Current workflow status | "User selected from choices" |
| **Template ID** | Database template identifier | 11 |
| **Version** | Number of preference changes | 1, 2, or 3 |
| **Validation** | Validation rounds completed | 0, 1, or 2 |
| **Reaction Name** | Chemical reaction identifier | (from RDF) |
| **SMILES** | Molecular structure notation | (standardized format) |
| **Conditions** | Reaction conditions | (from RDF) |
| **Solvent** | Solvent and ratio | dimethoxyethane/ethanol 2:1 |
| **Ratio** | Reagent/solvent ratio | 2:1 |
| **Temperature** | Reaction temperature | 25°C |
| **Reactants** | Number of reactants | 1 |
| **Reagent A** | Available reagent choices | List of 6+ options |
| **User Preference** | User's selected reagent | (selected or custom) |
| **Model Preference** | ML model recommendation | Tris(dibenzylideneacetone)dipalladium(0) ChemBeads |

---

## Key Decision Points Summary

1. **Step 5:** Template exists? → Use existing or create new
2. **Step 8:** How does user validate? → Accept model, select from choices, or enter custom
3. **Step 9:** Same molecule or new? → Branches to different scenarios
4. **Step 12:** New molecule or different choices? → Determines API call necessity
5. **Step 13/14:** What does user select? → Affects version and validation counts

---

## Color Code Legend

| Color | Meaning | Examples |
|-------|---------|----------|
| 🟦 **Teal** | User input or Synthia processing | Steps 1, 2, 12a |
| 🟦 **Purple** | Database lookup/RDF | Steps 3, 4 |
| 🟨 **Amber** | Decision diamond | Step 5 |
| 🟩 **Green** | Template/validated/choice selection | Steps 5a, 13c |
| 🟥 **Coral** | Generic/override/custom input | Steps 2a, 13b |
| 🟪 **Pink** | API calls/responses | Steps 6, 7, 12b |

---

## Common Workflow Paths

### **Path 1: Template Exists + User Accepts Model**
Step 1 → 2 → 3 → 4 → 5a → 6 → 7 → 8a → 9b (same molecule)
- **Result:** Quick path, minimal validation needed

### **Path 2: New Template + User Selects Alternative**
Step 1 → 2 → 3 → 4 → 5 (No) → 2a → (ends)
- **Result:** Generic template created, no API involvement

### **Path 3: Complex User Override**
Step 1 → 2 → 3 → 4 → 5a → 6 → 7 → 8c → 12b → 14c
- **Result:** Multiple API calls, version escalates to 3, higher validation

---

## Implementation Notes

- **Caching:** Same molecule doesn't trigger new Synthia or API calls unless choices change
- **User Flexibility:** Users can always override model preference with choices from list or custom entry
- **Progressive Validation:** Version and validation counts increase as user makes decisions
- **API Optimization:** API is only called when needed (new template scenario, new molecule, or new choices)

---

**Document Version:** 1.0  
**Last Updated:** 2026-07-24  
**For Detailed Implementation:** See the interactive HTML diagram in the repository
