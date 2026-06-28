# Part 2 KPI Experiment

## Business Context
Decision: whether to launch the new onboarding campaign experience.

## Business Problem
Determine if Treatment improves Paid Conversion Rate without harming refund rate, support burden, engagement or revenue quality.

## North Star Metric
Paid Conversion Rate.

Why: directly measures movement from signup to paying customer and drives revenue growth.

## Data Quality
Missing values: {'user_id': 0, 'signup_date': 0, 'experiment_group': 0, 'region': 0, 'device_type': 18, 'traffic_source': 24, 'plan_type': 0, 'visited_landing_page': 0, 'started_trial': 0, 'completed_onboarding': 0, 'converted_to_paid': 0, 'revenue_30d': 0, 'support_tickets_30d': 0, 'refund_requested': 0, 'days_to_convert': 1336, 'engagement_score': 14}
Duplicate user IDs: 8
Binary columns validated as 0/1.

## KPI Tree Summary
North Star -> Paid Conversion Rate.
Drivers: Landing Page Visits, Trial Starts, Onboarding Completion.
Guardrails: Refund Rate, Support Ticket Rate, Engagement Score.

## Hypothesis Test
Control conversion=0.0317
Treatment conversion=0.0699
p-value=0.001146

## Recommendation
Launch treatment with monitoring.

## Limitations
Single experiment period, missing engagement values, duplicate IDs.

## Screenshots Included
summary_metrics.png, hypothesis_test_output.png, kpi_tree_preview.png
