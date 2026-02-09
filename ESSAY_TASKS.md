# Progress Velocity Scorer: Task Definitions

This document defines the individual evaluation tasks that compose the Progress Velocity Scorer function. Each task evaluates a specific dimension of execution velocity, contributing to the final scalar output (0-1) that measures how fast a team is moving relative to reasonable expectations for their stage.

---

## Task 1: Temporal Duration Assessment

**Purpose**: Extract and categorize the duration the team has been working on the idea.

**Description**: Evaluate the `how_long_working` field to understand the temporal investment. This task must parse natural language descriptions of duration and categorize them into meaningful buckets that calibrate velocity expectations.

**Evaluation Criteria**:
- Parse explicit durations: "6 weeks," "3 months," "2 years"
- Interpret relative descriptions: "since last summer," "for about a year"
- Handle fuzzy boundaries: "we've been thinking about this for years but only started building in January"
- Distinguish between thinking/planning time vs. active building time
- Categorize into: Very Early (weeks), Early (1-3 months), Growth Stage (3-12 months), Extended (1+ years), Prolonged (2+ years)

**Response Scale**:
- VERY_SHORT: Weeks of work (highest velocity expectations)
- SHORT: 1-3 months (high velocity expectations)
- MODERATE: 3-12 months (moderate expectations)
- LONG: 1-2 years (elevated expectations)
- VERY_LONG: 2+ years (highest expectations for progress)

---

## Task 2: Technical Milestone Assessment

**Purpose**: Evaluate the level of technical progress achieved.

**Description**: Analyze the `how_far_along` field to assess what has been built. This task focuses specifically on the technical/product development dimension—what exists as a working system versus what remains conceptual.

**Evaluation Criteria**:
- Idea/research stage: Nothing built yet
- Prototype/demo: Something exists but not usable by real users
- Working MVP: Functional product that users can actually use
- Launched product: Available to the public with real usage
- Mature product: Multiple iterations, evolved based on feedback

**Positive Signals**:
- Evidence of shipped code/product
- Mentions of versions ("v2," "rebuilt," "on our third iteration")
- Descriptions of features that work, not features planned
- Technical specificity indicating real implementation

**Negative Signals**:
- Heavy focus on planning, research, or design without building
- "Working on" language without completion language
- Feature descriptions in future tense
- Vague technical claims without evidence

---

## Task 3: User Traction Assessment

**Purpose**: Evaluate the level of user adoption and engagement achieved.

**Description**: Analyze the `how_far_along` field in combination with `are_people_using` to assess user traction. This task evaluates not just whether users exist, but the nature and depth of that user adoption.

**Evaluation Criteria**:
- No users: Nothing shipped or shared
- Friends/family only: Early testing with known contacts
- Early adopters: Strangers are using the product
- Growing userbase: Users acquired through channels, not just personal networks
- Retained users: Evidence of repeat usage and engagement
- User-driven growth: Users bringing other users

**Positive Signals**:
- Specific user numbers
- Waitlist mentions
- User feedback being incorporated
- Organic growth language
- Retention metrics mentioned

**Negative Signals**:
- `are_people_using = false` with extended timeline
- Vague claims about "interest" without actual usage
- Only "potential users" or "target users"
- No specificity about user engagement

---

## Task 4: Revenue Progress Assessment

**Purpose**: Evaluate the level of revenue generation achieved.

**Description**: Analyze `how_far_along` in combination with `do_have_revenue` to assess commercial validation. This task evaluates whether the team has achieved the critical zero-to-one transition of someone paying for what they've built.

**Evaluation Criteria**:
- No revenue: Pre-revenue (expected early, concerning later)
- First revenue: At least one paying customer (profound achievement)
- Growing revenue: Multiple paying customers
- Meaningful revenue: MRR/ARR that indicates business viability
- Sustainable revenue: Path to profitability visible

**Positive Signals**:
- `do_have_revenue = true` (especially with short timeline)
- Specific revenue numbers (MRR, ARR, total revenue)
- Paying customer counts
- Pricing mentioned with evidence of payment
- Revenue growth trajectory

**Negative Signals**:
- `do_have_revenue = false` with extended timeline
- "Preparing to monetize" language after long building period
- No mention of revenue with 1+ year of work
- "Will charge eventually" without current monetization

---

## Task 5: Velocity Ratio Computation

**Purpose**: Compute the ratio of accomplishments to time invested.

**Description**: This task integrates temporal duration with milestone achievement to compute whether the team is moving faster or slower than expected for their stage. The same accomplishment means different things depending on when it was achieved.

**Evaluation Framework**:

For VERY_SHORT durations (weeks):
- MVP alone = exceptional
- Users = remarkable
- Revenue = extraordinary

For SHORT durations (1-3 months):
- MVP = expected
- Users = good
- Revenue = exceptional

For MODERATE durations (3-12 months):
- MVP = minimum
- Users = expected
- Revenue = good

For LONG durations (1-2 years):
- MVP only = concerning
- Users expected = minimum
- Revenue = expected

For VERY_LONG durations (2+ years):
- MVP only = very concerning
- Users without revenue = concerning
- Meaningful revenue = minimum expectation

**Response Scale**:
- STALLED: Time vastly exceeds progress; execution failure evident
- SLOW: Progress exists but significantly below typical velocity
- MODERATE: Reasonable progress for time invested
- FAST: Above-average velocity; accomplishing more in less time
- EXCEPTIONAL: Remarkable speed; compressing timelines dramatically

---

## Task 6: Execution Pattern Analysis

**Purpose**: Identify linguistic and behavioral patterns that indicate execution velocity.

**Description**: Analyze the `how_far_along` narrative for signals that indicate the team's relationship with speed, urgency, and action. This task looks beyond milestones to the patterns of execution.

**Positive Velocity Signals**:
- Urgency language: "launched immediately," "moved fast," "couldn't wait"
- Iteration evidence: "already pivoted," "rebuilt," "on version X"
- Week-based thinking: "In week 1... week 2..."
- Parallel progress: multiple things happening simultaneously
- Learning loops: "talked to users, then rebuilt"

**Negative Velocity Signals**:
- Perfectionism: "waiting until ready," "want it perfect," "not ready to launch"
- Planning emphasis: "extensive research," "refined business plan," "thorough analysis"
- Excuse patterns: "setbacks," "things took longer," "unexpected challenges"
- Passive language: "working on," "developing," "building toward"
- Future focus: "plan to," "will be," "going to"

**Response Scale**:
- LOW: Patterns indicate slow, hesitant, or blocked execution
- HIGH: Patterns indicate rapid, urgent, action-oriented execution

---

## Task 7: Constraint Context Evaluation

**Purpose**: Identify and weight legitimate constraints that affect velocity.

**Description**: Evaluate whether the `how_far_along` narrative mentions constraints that would reasonably affect velocity, and whether those constraints adequately explain the pace of progress.

**Legitimate Constraints**:
- Part-time work (keeping jobs)
- Bootstrapping without funding
- Hardware or deep-tech development
- Regulatory or enterprise sales cycles
- Geographic or market-specific challenges

**Constraint Evaluation**:
- Does the constraint explain the pace proportionately?
- Is the constraint mentioned as context or as excuse?
- Given the constraint, is progress reasonable?
- Have they maximized progress within constraints?

**Response Scale**:
- NO_CONSTRAINTS: Full-time team, no special barriers mentioned
- REASONABLE_CONSTRAINTS: Legitimate constraints with proportionate progress
- CONSTRAINT_EXCUSE: Constraints mentioned but don't fully explain slow progress
- CONSTRAINTS_OVERCOME: Constraints present but velocity remains high despite them

---

## Task 8: Boolean Signal Integration

**Purpose**: Integrate the high-signal boolean indicators with narrative assessment.

**Description**: Evaluate how the `are_people_using` and `do_have_revenue` booleans interact with the timeline and narrative to produce modified velocity assessment.

**Boolean Combinations**:

`users=true, revenue=true`:
- With short timeline: Exceptional velocity
- With long timeline: Good but concerning why it took so long

`users=true, revenue=false`:
- With short timeline: Good velocity, normal pre-revenue
- With long timeline: Concerning—why no monetization?

`users=false, revenue=false`:
- With short timeline: Acceptable, very early stage
- With long timeline: Alarming—years with nothing to show

`users=false, revenue=true` (unusual):
- Likely B2B with few large customers
- Evaluate based on revenue context

**Response Scale**:
- STRONG_POSITIVE: Booleans significantly boost velocity assessment
- WEAK_POSITIVE: Booleans slightly boost velocity assessment
- NEUTRAL: Booleans neither boost nor penalize
- WEAK_NEGATIVE: Booleans slightly penalize velocity assessment
- STRONG_NEGATIVE: Booleans significantly penalize velocity assessment

---

## Task 9: Holistic Velocity Scoring

**Purpose**: Provide an integrated, holistic assessment of execution velocity.

**Description**: Consider all dimensions together to produce a final velocity assessment. This task weighs the interaction of duration, milestones, patterns, constraints, and booleans to determine overall execution velocity.

**Integration Considerations**:
- A fatal flaw in velocity (years with nothing) overrides other positives
- Strong patterns compound (short time + users + revenue + urgency language)
- Constraints moderate but don't eliminate velocity assessment
- The fundamental question: "Is this team moving fast enough to win?"

**Holistic Assessment Questions**:
- Would a reasonable investor see strong execution capability?
- Does the timeline-to-accomplishment ratio suggest compounding advantage?
- Is this team likely to accelerate or decelerate from current velocity?
- Compared to successful startups at similar stages, how does velocity compare?

**Response Scale**:
- STALLED (0.0-0.2): Execution failure evident; something is fundamentally wrong
- SLOW (0.2-0.4): Progress exists but below successful startup velocity
- MODERATE (0.4-0.6): Reasonable velocity; competent but not exceptional
- FAST (0.6-0.8): Above-average velocity; accomplishing more in less time
- EXCEPTIONAL (0.8-1.0): Rocket velocity; compressing timelines dramatically

---

## Task Composition Notes

The Progress Velocity Scorer produces a single scalar output (0-1) by composing these nine tasks. The tasks are designed to:

1. **Decompose the assessment**: Each task evaluates a specific, orthogonal dimension of velocity
2. **Handle ambiguity**: Tasks surface signals that may be ambiguous in isolation but clarifying in combination
3. **Integrate booleans**: The boolean inputs serve as high-signal anchors that modify narrative interpretation
4. **Produce calibrated output**: The holistic task synthesizes dimensions into the final 0-1 score

The final score maps to the response scale defined in SPEC.md:
- 0.0-0.2: Stalled
- 0.2-0.4: Slow
- 0.4-0.6: Moderate
- 0.6-0.8: Fast
- 0.8-1.0: Exceptional

Each task contributes evidence toward this final assessment, with the holistic task serving as the integrating function that produces the calibrated scalar output.
