# AI Critiques of Featured Tableau Work

**Tool:** ChatGPT (OpenAI)  
**Date:** December 16–17, 2026  
**Framework:** Storytelling with Data — context, visual selection, clutter, focus, aesthetics and accessibility, and storytelling

## Pt. 1 — Tables margin-recovery plan

1. Keep Tables in one dark-red focus color and mute Bookcases and Supplies in gray. Anita should see the recommended recovery target first.
2. Expand the explanatory chart. The current empty space makes the labels and the three-way comparison unnecessarily small.
3. Rename `Sum (Profit)` to `Profit` and show the complete `Subcategory` header so the comparison reads in plain language.
4. Correct `Profitability` and `Losing` so misspellings don’t distract from the result.
5. Test the navigation before hiding worksheet tabs so a reader can still find the supporting views.

**Accepted:** Use one focus color and direct labels so Anita can identify the largest loss immediately.  
**Rejected:** Adding discount rate to the recommendation chart. It belongs on the exploratory view; on the recommendation it adds a second question to the margin-recovery decision.

## Pt. 2 — Account portfolio and discount policy

1. Remove customer names and other personal fields; Marcus can make a policy decision with aggregates, and the workbook is public.
2. Separate service costs from discounts. Marcus needs the estimated value of changing a discount rule, not the dollar amount of a different problem.
3. Use one focus color and plain labels, including `Net Contribution`, so the audience can identify the affected tier without decoding a legend.
4. Remove the assignment prompts from Design Justification so it reads as a short business explanation.
5. Use clear navigation among the exploratory, applied, and justification views so reviewers can verify the support for the recommendation.

**Accepted:** Separate the discount question from service costs, and use direct dollar labels with one focus color for the 30% cap so Marcus can compare the two totals without a legend.  
**Rejected:** Replacing the policy comparison with a customer-level scatterplot. It would show variation across accounts, but hundreds of marks would hide how much the 30% cap changes total discounts.

## Pt. 4 — Wildcat Rewards pilot

1. Fit the dashboard so the Texas label and callout aren’t clipped. Jordan needs the counts to judge the size of the pilot.
2. Use one navy focus color for Texas and Colorado and one neutral line at the 670-cutoff nationwide rate so the two states read as a single choice against a clear benchmark.
3. Keep the exploratory dashboard as the portfolio entry point so readers can find the analysis before or after the recommendation.
4. Test the map filter, highlight action, and back buttons so the experience works with tabs hidden.
5. Say “vertical bar chart” in the justification so it accurately explains the comparison people see.

**Accepted:** Fix sizing and use one focus color because both states are part of one decision.  
**Rejected:** Switching to a map. Bars on a common scale make 56.52%, 42.77%, and 20.35% easy to compare; state size on a map would distort the comparison.

## How I used the results

I recorded each accepted and rejected suggestion in my portfolio-refinement outline, applied the accepted changes in Tableau, and checked every number against the course data myself. AI did not generate or change any figures.
