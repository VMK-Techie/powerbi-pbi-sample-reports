# Power BI sample reports

Download a PBIX and open it in Power BI Desktop. Each file contains 12 months of synthetic 2025 data, three segments, six DAX measures and three report pages. Use the segment slicer to explore the monthly trend and detail. Currency is USD. Medicare and Medicaid examples use illustrative plan operations metrics.

| Report | Pages |
| --- | --- |
| [Finance Banking](Finance-Banking.pbix) | Interest earnings · Operating efficiency · Credit losses |
| [Financial Planning and Analysis](Financial-Planning-and-Analysis.pbix) | Budget performance · Operating performance · Cash and forecast |
| [Insurance Underwriting](Insurance-Underwriting.pbix) | Underwriting performance · Loss and expense · Renewal cohort |
| [Property Casualty Claims](Property-Casualty-Claims.pbix) | Claim flow · Settlement performance · Closure quality |
| [Healthcare Claims](Healthcare-Claims.pbix) | Adjudication · Payment mix · Processing performance |
| [Medicare](Medicare.pbix) | Medicare Advantage cost · Acute utilization · Part D pharmacy |
| [Medicaid](Medicaid.pbix) | Managed care funding · Service use · Encounter acceptance |

## Metric definitions

### Finance Banking

Asset-days sum daily earning-asset balances. Net interest margin uses a fixed 365-day annualization. Efficiency uses net interest income plus fees.

| Measure | Calculation |
| --- | --- |
| Net interest income | `InterestEarned-InterestPaid` |
| Net interest margin | `365*(InterestEarned-InterestPaid)/AssetDays` |
| Fee income | `Fees` |
| Efficiency ratio | `OperatingCosts/(InterestEarned-InterestPaid+Fees)` |
| Net charge-offs | `Chargeoffs-Recoveries` |
| Recovery to charge-off ratio | `Recoveries/Chargeoffs` |

### Financial Planning and Analysis

Budget and forecast are frozen before each month. Forecast WAPE divides total absolute business-unit/month error by total actual revenue. Capex is a positive cash outflow.

| Measure | Calculation |
| --- | --- |
| Revenue variance | `Revenue-Budget` |
| Revenue variance pct | `(Revenue-Budget)/Budget` |
| Operating income | `Revenue-DirectCosts-Overhead` |
| Operating margin | `(Revenue-DirectCosts-Overhead)/Revenue` |
| Free cash flow | `CashFromOperations-Capex` |
| Forecast WAPE | `AbsoluteError/Revenue` |

### Insurance Underwriting

Net-of-reinsurance property and casualty portfolio. Combined ratio adds loss and loss adjustment expense over earned premium to underwriting expense over written premium. Retention uses finalized eligible expiry cohorts.

| Measure | Calculation |
| --- | --- |
| Earned premium | `EarnedPremium` |
| Combined ratio | `LossAndLAE/EarnedPremium+Expenses/WrittenPremium` |
| Loss and LAE ratio | `LossAndLAE/EarnedPremium` |
| Underwriting expense ratio | `Expenses/WrittenPremium` |
| Renewed policies | `Renewed` |
| Renewal retention | `Renewed/Eligible` |

### Property Casualty Claims

Counts reflect opening and closure events in the reporting month. Severity uses cumulative paid amounts on claims closed in that month. Reopens are attributed to the original closure cohort after 30 days of observation.

| Measure | Calculation |
| --- | --- |
| New claims | `Opened` |
| Closures per new claim | `Closed/Opened` |
| Paid severity on closures | `PaidOnClosed/Closed` |
| Mean days to close | `ClosureDays/Closed` |
| Reopened within 30 days | `Reopened` |
| Reopen rate | `Reopened/Closed` |

### Healthcare Claims

Claim-header counts use the final adjudication month. Denied claims are fully denied. First-pass claims completed without manual rework. Plan share uses allowed amounts before member cost sharing.

| Measure | Calculation |
| --- | --- |
| Adjudicated claims | `Adjudicated` |
| Denial rate | `Denied/Adjudicated` |
| Plan paid amount | `PlanPaid` |
| Plan share of allowed | `PlanPaid/Allowed` |
| Mean processing days | `ProcessingDays/Adjudicated` |
| First-pass rate | `FirstPass/Adjudicated` |

### Medicare

Synthetic Medicare Advantage population with Part D coverage. Medical payments exclude pharmacy. Admissions and emergency department visits are per 1,000 member-months without annualization. Part D payments represent the plan portion.

| Measure | Calculation |
| --- | --- |
| Medical plan payments | `PlanPaid` |
| Medical paid PMPM | `PlanPaid/MemberMonths` |
| Admissions per 1000 member-months | `1000*Admissions/MemberMonths` |
| ED visits per 1000 member-months | `1000*EDVisits/MemberMonths` |
| Part D plan paid per fill | `PartDPaid/Fills` |
| Fills per member-month | `Fills/MemberMonths` |

### Medicaid

Synthetic Medicaid managed-care population. Capitation is revenue to the plan. Eligibility groups are mutually exclusive per member-month. Encounter acceptance counts unique encounters accepted on first submission against all first submissions in the cohort.

| Measure | Calculation |
| --- | --- |
| Capitation revenue | `Capitation` |
| Capitation PMPM | `Capitation/MemberMonths` |
| Medical paid PMPM | `PlanPaid/MemberMonths` |
| Visits per 1000 member-months | `1000*Visits/MemberMonths` |
| Submitted encounters | `Submitted` |
| First submission acceptance | `Accepted/Submitted` |

Each term in these formulas sums its filtered monthly inputs before division. Ratios return blank for a zero denominator.
