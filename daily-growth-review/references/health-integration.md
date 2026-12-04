# Health Integration V3.1

Read health data only when the user authorizes it and it is relevant to the review. Prefer real Apple Health or wearable records. Report source, date range, coverage, units, baseline window, and uncertainty. Use health as contextual evidence for recovery and planning, never as diagnosis or automatic cause. Missing values remain null. Compare like with like and use `insufficient_data` when coverage is inadequate. External health summaries require separate authorization.

```yaml
health_context:
  date_range: {start: null, end: null, timezone: null}
  source: null
  access_status: not_requested
  metrics: []
  baseline_window_days: null
  observations: []
  impact_hypotheses: []
  alternative_explanations: []
  uncertainty: []
  plan_adjustment: null
  external_summary_authorized: false
```
