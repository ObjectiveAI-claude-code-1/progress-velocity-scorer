Create a scalar function that evaluates execution velocity from YC application evidence.

Input schema (object with these fields):
- how_long_working (string): How long the team has been working on this idea
- how_far_along (string): Description of current progress
- are_people_using (boolean): Whether people are using the product
- do_have_revenue (boolean): Whether there is revenue

This is a SCALAR function that outputs a single number between 0 and 1.

Evaluation criteria:
- Compare accomplishments to time invested
- Same progress in 2 months vs 3 years means very different execution capability
- Velocity archetypes: Rockets (weeks to MVP), Steady Climbers (months), Stalled (years with little progress)

Response scale:
1. Stalled (0.0-0.2): Long time working with little to show; execution problems evident
2. Slow (0.2-0.4): Progress exists but below typical startup velocity
3. Moderate (0.4-0.6): Reasonable progress for time invested; steady but not exceptional
4. Fast (0.6-0.8): Above-average velocity; accomplishing more in less time
5. Exceptional (0.8-1.0): Remarkable speed; rapid MVP, quick user acquisition, fast iteration

Strong signals: MVP in weeks not years, first users within months, rapid iteration
Weak signals: Years of development with minimal traction, long gaps between milestones