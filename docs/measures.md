# Measures and KPI definitions

The names below are verified measure references in visual definitions inside the preserved PBIX. Definitions are based on the adjacent companion model and remain subject to comparison with the embedded model. No DAX formula is reproduced: formulas could be read from `model.bim`, but their identity with this PBIX's embedded model could not be verified.

| Measure referenced by the report | Meaning in the companion model |
| --- | --- |
| Events with backup | Count of selected simulated events with a backup supplier. |
| Events without backup | Count of selected simulated events without a backup supplier. |
| Heatmap color | Display color based on median recovery days. |
| Import YoY | Relative change against the previous-year import value. |
| Import share | Import value as a share of the national trade denominator, retaining the time context. |
| Import value EUR | Total import value in EUR in the selected trade context. |
| Latest YoY | Year-over-year import growth for 2025. |
| Latest import share | National import share for 2025. |
| Latest imports EUR | Import value for the fixed latest snapshot year, 2025. |
| Latest top ten country imports EUR | Top-ten country import values for 2025. |
| Latest top three share | Combined import share of the top three partner countries in 2025. |
| Loss difference USD | Difference between group median simulated losses; blank if either group is absent. |
| Median recovery days | Median full_recovery_days in the selected simulated events. |
| Median recovery with backup | Median recovery days in the backup-supplier group. |
| Median recovery without backup | Median recovery days in the group without a backup supplier. |
| Median simulated loss USD | Median simulated revenue_loss_usd; not an observed financial loss. |
| P90 recovery days | Inclusive 90th percentile of simulated full_recovery_days. |
| Priority color | Display color for review classification. |
| Recovery difference days | Median without backup minus median with backup; blank if either group is absent. |
| Recovery threshold value | Selected recovery-days threshold; companion-model default is 60 days. |
| Review flag | Numeric flag for a region whose no-backup median exceeds the selected threshold and has positive trade exposure. |
| Review priority | Text classification for regions with trade exposure and no-backup observations, based on the recovery threshold. |
| Share change vs 2019 pp | Change in national import share against 2019, in percentage points. |
| Simulated events | Count of Automotive disruption rows in the selected simulation context. |
| Top ten country imports EUR | Import value restricted to countries ranked within the top ten. |

National-share interpretation: the companion denominator removes country and macroregion filters while retaining time selection. A filtered country's share is therefore its contribution to national imports, rather than a renormalized selection share. “Latest” measures use 2025 explicitly; they should not be described as dynamically tracking the newest year without changing and verifying the model.

Calendar filters apply to trade only. A 2019–2025 trade selection does not date the simulated events. Paired backup differences are group comparisons and must be read with group counts. Color measures are presentation logic rather than business KPIs.
