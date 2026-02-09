# Progress Velocity Scorer: Philosophy and Design

## Purpose and Rationale

The Progress Velocity Scorer is an ObjectiveAI scalar function designed to evaluate one of the most telling signals in startup assessment: the ratio of accomplishment to time invested. This function emerges from a fundamental insight that has shaped Y Combinator's approach to founder evaluation for nearly two decades—what matters is not merely what a team has built, but how quickly they built it.

Time is the great equalizer and the ultimate revealer. Two startups might both have an MVP and ten users. But if one achieved this in six weeks while the other required three years, they represent fundamentally different propositions. The first demonstrates execution velocity that compounds over time; the second suggests either persistent obstacles or fundamental capability gaps that will likely continue to impede progress.

This function exists to quantify that differential—to transform the qualitative assessment of "are these people fast?" into a calibrated scalar between 0 and 1 that can inform investment decisions, identify execution problems early, and surface the rockets from the steady climbers from the stalled.

## Input Schema and Data Sources

The function accepts four inputs drawn from Y Combinator application materials:

**how_long_working** (string): A free-text description of the team's temporal investment. This might range from "2 weeks" to "started as a PhD project 4 years ago." The language itself carries signal—founders who think in weeks versus years often have different relationships with urgency.

**how_far_along** (string): A description of current progress. This encompasses technical development, user acquisition, revenue generation, partnerships, and any other meaningful milestones. The richness of this field varies enormously—some founders describe a deployed product with paying customers; others describe an idea and a pitch deck.

**are_people_using** (boolean): A binary indicator of whether the product has achieved any user adoption. This simple yes/no carries profound weight—the gap between zero users and one user is often larger than the gap between one user and a thousand.

**do_have_revenue** (boolean): A binary indicator of whether the startup has generated any revenue. Like user adoption, the zero-to-one transition matters more than magnitude in early-stage assessment.

These four inputs create a multidimensional space for velocity assessment. The function must learn to navigate the complex relationships between time, progress, users, and revenue to produce a meaningful scalar output.

## The Philosophy of Velocity

### Why Velocity Matters

Velocity is not merely a proxy for effort—it is a proxy for the entire system of a startup working correctly. High-velocity teams typically exhibit:

- **Clear vision** that enables rapid decision-making without endless deliberation
- **Technical competence** that translates intention into implementation without bottlenecks
- **Bias to action** that prioritizes learning through doing over planning in the abstract
- **Ability to focus** on what matters and ignore what doesn't
- **Resilience** that converts obstacles into temporary setbacks rather than permanent barriers

Conversely, low velocity often signals:

- **Coordination failures** where founders cannot align on direction
- **Perfectionism** that prevents shipping imperfect-but-useful work
- **Analysis paralysis** where decisions are perpetually deferred
- **Mismatch between ambition and capability** where the team lacks the skills their vision requires
- **External obstacles** (jobs, personal circumstances, funding constraints) that limit available time

The function must recognize that velocity is not just about hours worked—it's about outcomes achieved per unit of time invested.

### The Relativity of Progress

Progress is meaningless without temporal context. Consider these scenarios:

**Scenario A**: "We've built a working prototype and have 50 beta users providing feedback."
**Scenario B**: "We've built a working prototype and have 50 beta users providing feedback."

These descriptions are identical, but their implications differ radically based on duration:

- In 6 weeks: Exceptional velocity—this team moves fast
- In 6 months: Good velocity—solid execution for a part-time effort
- In 2 years: Concerning velocity—something is impeding progress
- In 5 years: Alarming velocity—serious questions about execution capability

The function must internalize this relativity, understanding that the same milestone means different things depending on when it was achieved.

## Velocity Archetypes

### Rockets (0.8-1.0)

Rockets are teams that seem to compress time. They move from idea to MVP in weeks, not months. They acquire their first users almost immediately. They iterate rapidly, sometimes shipping multiple versions per day. Their applications read like highlight reels of accomplishment compressed into impossibly short timeframes.

Linguistic signals of Rockets:
- Timeframes measured in weeks, not months
- Multiple distinct milestones achieved
- Evidence of rapid iteration ("we've already pivoted twice")
- User/customer language appears early
- Revenue appears before it "should"

Example: "We started 8 weeks ago. In week 1 we built the MVP. Week 2 we launched on HackerNews and got 200 signups. Week 3-4 we talked to every user and rebuilt the core experience. Week 5 we launched the paid tier and had our first customer. We now have 15 paying customers and $3K MRR."

This is exceptional velocity—major milestones (MVP, launch, users, paying customers, meaningful MRR) in under two months.

### Steady Climbers (0.4-0.7)

Steady Climbers demonstrate competent execution at a sustainable pace. They make meaningful progress month over month. They aren't setting speed records, but they're consistently moving forward. Many successful startups began as Steady Climbers—not everyone needs to be a Rocket.

Linguistic signals of Steady Climbers:
- Timeframes in months
- Clear progression of milestones
- Evidence of sustained effort
- Reasonable explanations for pace (jobs, bootstrapping, etc.)
- Progress that makes sense given constraints

Example: "We've been working on this for 9 months while keeping our jobs. In months 1-3 we validated the problem through 40 customer interviews. Months 4-6 we built the MVP. Months 7-9 we've been doing a private beta with 30 users from our waitlist."

This is reasonable velocity—constrained by part-time work, but showing consistent progress and thoughtful sequencing.

### Stalled (0.0-0.3)

Stalled teams have been working for extended periods with disproportionately little to show. The time invested vastly exceeds the progress achieved. This doesn't necessarily mean the founders are bad—they might be dealing with personal circumstances, resource constraints, or have been spinning their wheels on an approach that isn't working. But it does mean that something is wrong with the system.

Linguistic signals of Stalled teams:
- Timeframes in years
- Vague or minimal accomplishments
- Heavy on planning, light on execution
- Excuses or justifications for pace
- Milestones that should take weeks have taken months or years

Example: "We've been working on this idea for 3 years. We spent the first two years doing market research and refining our business plan. This year we started building the product and have an early prototype we're still working on. We haven't launched yet because we want to make sure it's perfect."

This is concerning velocity—three years of work with only a prototype and no users. The emphasis on "perfection" over shipping suggests execution patterns that will continue to impede progress.

## Evaluation Dimensions

The function must assess several interconnected dimensions:

### 1. Temporal Calibration

The first task is understanding how long the team has been working. This requires parsing natural language descriptions:
- Explicit durations: "6 weeks," "3 months," "2 years"
- Relative descriptions: "since last summer," "for about a year"
- Fuzzy boundaries: "we've been thinking about this for years but only started building in January"

The function must extract meaningful duration information and calibrate expectations accordingly.

### 2. Accomplishment Assessment

The second task is understanding what has been achieved. Key accomplishment categories include:

**Technical milestones**:
- Idea/research stage
- Prototype/demo
- Working MVP
- Launched product
- Mature product with iteration history

**User milestones**:
- No users
- Friends/family users
- Strangers using the product
- Users acquired through public channels
- Retention and repeat usage
- User-driven growth

**Revenue milestones**:
- No revenue
- First dollar
- Multiple paying customers
- Meaningful MRR/ARR
- Path to sustainability visible

**Operational milestones**:
- Incorporated
- Raised funding
- Hired team members
- Established partnerships

### 3. Velocity Computation

With duration and accomplishments understood, the function must compute the ratio. This is not simple division—the relationship between time and expected progress is nonlinear.

Very early stages (weeks): Even an MVP is impressive
Early stages (1-3 months): MVP expected, users hoped for
Growth stages (3-12 months): Users expected, revenue hoped for
Extended stages (1+ years): Revenue expected, meaningful traction required

The function must recognize that expectations escalate with time, and that the same accomplishment means less the longer it took to achieve.

### 4. Context Sensitivity

The function must be sensitive to contextual factors that affect velocity:

**Full-time vs. part-time**: A team working nights and weekends cannot be held to the same velocity standard as full-time founders. But if they've been part-time for three years, that's still concerning.

**Technical complexity**: A hardware startup or deep-tech company moves slower than a simple SaaS. But "hardware is hard" shouldn't excuse three years with nothing to show.

**Market education**: Some products require educating customers about a new category. This slows initial traction but shouldn't slow building.

**Regulatory/enterprise barriers**: B2B enterprise and regulated industries have longer sales cycles. But the product itself should still be built quickly.

### 5. Boolean Signal Integration

The are_people_using and do_have_revenue booleans provide high-signal anchors:

**Users = true**: Something exists that people are willing to try. This alone places the team ahead of many applicants.

**Users = false**: After significant time, no users suggests either nothing has been built, or what's been built hasn't been shared. Both are concerning.

**Revenue = true**: Someone values this enough to pay. Even $1 of revenue is a profound achievement.

**Revenue = false**: Expected early on, concerning after extended periods.

The booleans modify velocity assessment: revenue=true with a short timeline is exceptional; revenue=false with a long timeline raises questions.

## Response Scale Philosophy

### Stalled (0.0-0.2)

These are teams where something is fundamentally wrong with execution. The time invested vastly exceeds reasonable expectations for the progress achieved. Common patterns:
- Years of work with only an idea or prototype
- No users despite extended building periods
- Language heavy on planning, light on doing
- Excuses or justifications that suggest ongoing impediments

A score in this range doesn't necessarily mean the founders are unsuitable—it means their current approach isn't working and would need to change dramatically for the startup to succeed.

### Slow (0.2-0.4)

These teams are making progress, but below the velocity typical of successful startups. They might succeed eventually, but they're not demonstrating the execution speed that correlates with breakout success. Common patterns:
- Reasonable progress stretched over too much time
- Milestones achieved but not rapidly
- Clear effort but inefficient conversion to outcomes

### Moderate (0.4-0.6)

These teams demonstrate reasonable velocity for their stage and constraints. They're not exceptional, but they're competent. Many solid companies emerge from this category. Common patterns:
- Progress that makes sense given timeframe
- Milestones achieved roughly on schedule
- Neither remarkably fast nor concerningly slow

### Fast (0.6-0.8)

These teams are outperforming typical velocity expectations. They accomplish more in less time than average. They demonstrate the execution capability that investors seek. Common patterns:
- Ahead of schedule on most dimensions
- Multiple milestones compressed into short timeframes
- Evidence of rapid learning and iteration

### Exceptional (0.8-1.0)

These are the Rockets—teams that compress timelines dramatically. They achieve in weeks what others take months to accomplish. They often have users and revenue before it seems possible. Common patterns:
- Timeline that seems impossibly short
- Major milestones (MVP, users, revenue) achieved in weeks
- Evidence of extreme focus and execution capability
- "How did they do that in that time?" reaction

## Signal Interpretation

### Strong Positive Signals

1. **MVP in weeks**: Building something usable in 2-4 weeks demonstrates focus and capability
2. **First users within months of starting**: Shipping early shows bias to action
3. **Revenue before it "should" exist**: Charging early shows commercial instinct
4. **Rapid iteration evidence**: "We've already pivoted twice" or "on version 4" shows learning speed
5. **Compressed timelines**: Achieving multiple milestones in weeks/months, not years
6. **Urgency language**: "We launched immediately," "We moved fast," "We couldn't wait"

### Strong Negative Signals

1. **Years without traction**: Extended periods with minimal user/revenue progress
2. **Vague accomplishments**: "We've been working on this" without concrete milestones
3. **Perfectionism language**: "We're waiting until it's ready," "We want it to be perfect"
4. **Research/planning emphasis**: "We've done extensive market research" without building
5. **Excuse patterns**: "We had setbacks," "Things took longer than expected" (repeatedly)
6. **Misaligned timelines**: 2 years to build a simple CRUD app

### Ambiguous Signals (Context-Dependent)

1. **Part-time work**: Reasonable but compounds velocity expectations
2. **Multiple pivots**: Could be rapid learning or chronic indecision
3. **Technical complexity claims**: Could be legitimate or excuse-making
4. **Market education needs**: Sometimes real, sometimes copium
5. **Enterprise/regulated market**: Longer cycles expected but build speed should remain high

## Philosophical Underpinnings

### The Bias Toward Action

This function is grounded in a philosophical commitment to action over contemplation in the startup context. Building beats planning. Shipping beats polishing. Users beat projections. Revenue beats forecasts.

This doesn't mean planning is worthless—it means that in the early-stage startup context, excessive planning is usually a sign of fear, uncertainty, or avoidance. Successful founders tend to default to action and course-correct based on real feedback rather than hypothetical analysis.

### The Compounding Nature of Velocity

Velocity differences compound over time. A team that moves twice as fast doesn't just get there faster—they have more iterations, more learning cycles, more opportunities to find product-market fit. Over a multi-year startup journey, velocity differences become massive outcome differences.

This function attempts to identify early velocity indicators that will compound into long-term execution advantages.

### Fairness and Constraints

The function must balance velocity assessment with recognition that constraints exist. Part-time founders, founders with caring responsibilities, founders bootstrapping without funding—all face real constraints that affect velocity.

The function should be calibrated to recognize legitimate constraints while still honestly assessing the ratio of accomplishment to available time. Even a part-time founder who's been working for three years should have something to show.

## Use Cases

### YC Application Screening

The primary use case: evaluating YC applications to identify teams with strong execution velocity. High-velocity teams are disproportionately likely to succeed and represent strong investment candidates.

### Portfolio Monitoring

For existing investments, tracking velocity over time can identify companies that are accelerating (positive signal) or decelerating (potential intervention needed).

### Founder Self-Assessment

Founders can use the function to honestly assess their own velocity and identify whether their pace is competitive with successful startups.

### Comparative Analysis

When evaluating multiple opportunities, velocity scores provide a calibrated dimension for comparison alongside other factors.

## Conclusion

The Progress Velocity Scorer distills a complex, multidimensional assessment into a single scalar: how fast is this team moving relative to reasonable expectations? By evaluating the ratio of accomplishments to time invested, the function surfaces a fundamental quality that distinguishes successful startups from the rest—the ability to execute rapidly, learn quickly, and compress timelines that others would consider fixed.

A high score doesn't guarantee success, and a low score doesn't guarantee failure. But across the population of startups, velocity is one of the strongest leading indicators we have. This function attempts to measure it honestly, fairly, and consistently.
