# Progress Velocity Scorer

A scalar function that evaluates startup execution velocity by comparing accomplishments to time invested.

## Overview

This function analyzes YC application evidence to assess how fast a startup team is moving. It takes four inputs describing the team's timeline and progress, and outputs a single score between 0 and 1 representing velocity.

## Input Schema

| Field | Type | Description |
|-------|------|-------------|
| `how_long_working` | string | How long the team has been working on this idea. Can be explicit durations ("6 weeks", "3 months", "2 years") or relative descriptions ("since last summer", "for about a year"). |
| `how_far_along` | string | Description of current progress including technical development, user acquisition, revenue generation, and milestones. |
| `are_people_using` | boolean | Whether people are currently using the product. |
| `do_have_revenue` | boolean | Whether the startup has generated any revenue. |

## Output Scale

The function returns a scalar between 0 and 1:

| Score Range | Category | Description |
|-------------|----------|-------------|
| 0.0 - 0.2 | **Stalled** | Execution failure evident. Years of work with little to show. |
| 0.2 - 0.4 | **Slow** | Progress exists but below typical successful startup velocity. |
| 0.4 - 0.6 | **Moderate** | Reasonable velocity. Competent execution but not exceptional. |
| 0.6 - 0.8 | **Fast** | Above-average velocity. Accomplishing more in less time. |
| 0.8 - 1.0 | **Exceptional** | Rocket velocity. Compressing timelines dramatically. |

## Evaluation Dimensions

The function evaluates velocity across 6 dimensions:

1. **Temporal Duration** - Categorizes how long the team has been working (weeks → years)
2. **Milestone Achievement** - Evaluates what has been built (idea → mature product with users and revenue)
3. **Velocity Ratio** - Computes accomplishments relative to time invested
4. **Execution Patterns** - Identifies linguistic signals of speed (urgency vs. perfectionism)
5. **Boolean Signal Integration** - Weighs user and revenue indicators against timeline
6. **Holistic Assessment** - Integrates all dimensions into final score

## Philosophy

The same accomplishment means very different things at different timelines:

- **8 weeks with MVP, users, and revenue** → Exceptional velocity
- **18 months with MVP, users, but no revenue** → Concerning
- **3 years with just a prototype** → Stalled

Time is the great equalizer. Two startups might both have an MVP and ten users, but if one achieved this in six weeks while the other required three years, they represent fundamentally different execution capabilities.

## Example Usage

```json
{
  "how_long_working": "8 weeks",
  "how_far_along": "We built the MVP in week 1, launched on HackerNews week 2 and got 200 signups. Week 3-4 we talked to every user and rebuilt the core experience. Week 5 we launched paid tier. We now have 15 paying customers and $3K MRR.",
  "are_people_using": true,
  "do_have_revenue": true
}
```

Expected output: ~0.85 (Exceptional velocity)

```json
{
  "how_long_working": "3 years",
  "how_far_along": "We spent the first two years doing market research and refining our business plan. This year we started building and have an early prototype. We haven't launched yet because we want it to be perfect.",
  "are_people_using": false,
  "do_have_revenue": false
}
```

Expected output: ~0.15 (Stalled)
