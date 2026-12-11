# Power BI sample reports

Seven standalone reports with embedded synthetic 2025 data. Each has ten tabs and 30 filter-aware DAX measures. Download a PBIX and open it in Power BI Desktop.

| Report | Compare by | Tabs |
| --- | --- | --- |
| [Finance Banking](Finance-Banking.pbix) | Branch | Interest earnings · Operating efficiency · Credit losses · Asset yield · Revenue mix · Branch contribution · Deposit acquisition · Loan origination · Credit production · Servicing workload |
| [Financial Planning and Analysis](Financial-Planning-and-Analysis.pbix) | Business unit | Budget performance · Operating performance · Cash and forecast · Revenue plan · Gross profit · Overhead absorption · Forecast bias · Capital intensity · Cash conversion · Labor productivity |
| [Insurance Underwriting](Insurance-Underwriting.pbix) | Product | Underwriting performance · Loss and expense · Renewal cohort · Premium recognition · Underwriting profit · New business conversion · Acquisition economics · Exposure and frequency · Renewal attrition · New premium mix |
| [Property Casualty Claims](Property-Casualty-Claims.pbix) | Claim line | Claim flow · Settlement performance · Closure quality · Resolution speed · Intake triage · Litigation exposure · Recovery operations · Recovery dollars · Handling expense · Settlement disputes |
| [Healthcare Claims](Healthcare-Claims.pbix) | Service line | Adjudication · Payment mix · Processing performance · Denial mix · Cost sharing · Unit economics · Rework load · Appeal outcomes · Timely processing · Payment accuracy |
| [Medicare](Medicare.pbix) | Market | Medicare Advantage cost · Acute utilization · Part D pharmacy · Total plan spending · Inpatient intensity · Emergency care · Primary care access · Discharge follow-up · Generic dispensing · Specialty pharmacy |
| [Medicaid](Medicaid.pbix) | Eligibility group | Managed care funding · Service use · Encounter acceptance · Medical cost coverage · Encounter rework · Primary care · Behavioral health · Transportation access · Eligibility renewal · Care coordination |

Each page has three KPI cards, a segment slicer, a chronological trend, a ranked segment comparison, and a detail table. Select a segment to recalculate the page. Amounts are USD.

## Reading the formulas

Each input sums across the selected months and segments before division. A zero denominator returns blank. PMPM means per member-month. For FP&A, AbsoluteError and Shortfall are calculated separately for each month and business unit before summing. Supplemental operational inputs are synthetic. Timing windows refer to the named reporting cohort. The Medicare and Medicaid measures illustrate plan operations.

## Finance Banking

Asset-days sum daily earning-asset balances. Net interest margin uses a fixed 365-day annualization. Efficiency uses net interest income plus fees.

| Tab | Measure | Formula |
| --- | --- | --- |
| Interest earnings | Net interest income | `InterestEarned-InterestPaid` |
| Interest earnings | Net interest margin | `365*(InterestEarned-InterestPaid)/AssetDays` |
| Interest earnings | Interest earned | `InterestEarned` |
| Operating efficiency | Fee income | `Fees` |
| Operating efficiency | Efficiency ratio | `OperatingCosts/(InterestEarned-InterestPaid+Fees)` |
| Operating efficiency | Operating costs | `OperatingCosts` |
| Credit losses | Net charge-offs | `Chargeoffs-Recoveries` |
| Credit losses | Recovery to charge-off ratio | `Recoveries/Chargeoffs` |
| Credit losses | Gross charge-offs | `Chargeoffs` |
| Asset yield | Annualized earning asset yield | `365*InterestEarned/AssetDays` |
| Asset yield | Interest cost on earning assets | `365*InterestPaid/AssetDays` |
| Asset yield | Interest paid | `InterestPaid` |
| Revenue mix | Operating revenue | `InterestEarned-InterestPaid+Fees` |
| Revenue mix | Fee share of revenue | `Fees/(InterestEarned-InterestPaid+Fees)` |
| Revenue mix | Net interest share | `(InterestEarned-InterestPaid)/(InterestEarned-InterestPaid+Fees)` |
| Branch contribution | Pre-provision operating profit | `InterestEarned-InterestPaid+Fees-OperatingCosts` |
| Branch contribution | Pre-provision margin | `(InterestEarned-InterestPaid+Fees-OperatingCosts)/(InterestEarned-InterestPaid+Fees)` |
| Branch contribution | Revenue per operating dollar | `(InterestEarned-InterestPaid+Fees)/OperatingCosts` |
| Deposit acquisition | New deposit accounts | `NewAccounts` |
| Deposit acquisition | Funded accounts | `Funded` |
| Deposit acquisition | New account funding rate | `Funded/NewAccounts` |
| Loan origination | Applications received | `Applications` |
| Loan origination | Approved applications | `Approved` |
| Loan origination | Approval rate | `Approved/Applications` |
| Credit production | Funded loans | `FundedLoans` |
| Credit production | Originated principal | `Principal` |
| Credit production | Average funded loan | `Principal/FundedLoans` |
| Servicing workload | Service cases | `Cases` |
| Servicing workload | Cases within service target | `InTarget` |
| Servicing workload | Servicing target attainment | `InTarget/Cases` |

## Financial Planning and Analysis

Budget and forecast are frozen before each month. Forecast WAPE divides total absolute business-unit/month error by total actual revenue. Capex is a positive cash outflow.

| Tab | Measure | Formula |
| --- | --- | --- |
| Budget performance | Revenue variance | `Revenue-Budget` |
| Budget performance | Revenue variance pct | `(Revenue-Budget)/Budget` |
| Budget performance | Actual revenue | `Revenue` |
| Operating performance | Operating income | `Revenue-DirectCosts-Overhead` |
| Operating performance | Operating margin | `(Revenue-DirectCosts-Overhead)/Revenue` |
| Operating performance | Total operating costs | `DirectCosts+Overhead` |
| Cash and forecast | Free cash flow | `CashFromOperations-Capex` |
| Cash and forecast | Forecast WAPE | `AbsoluteError/Revenue` |
| Cash and forecast | Cash from operations | `CashFromOperations` |
| Revenue plan | Approved revenue budget | `Budget` |
| Revenue plan | Revenue attainment | `Revenue/Budget` |
| Revenue plan | Budget shortfall dollars | `Shortfall` |
| Gross profit | Gross profit dollars | `Revenue-DirectCosts` |
| Gross profit | Gross margin | `(Revenue-DirectCosts)/Revenue` |
| Gross profit | Direct cost ratio | `DirectCosts/Revenue` |
| Overhead absorption | Overhead spend | `Overhead` |
| Overhead absorption | Overhead as share of sales | `Overhead/Revenue` |
| Overhead absorption | Gross profit to overhead | `(Revenue-DirectCosts)/Overhead` |
| Forecast bias | Forecast revenue | `Forecast` |
| Forecast bias | Signed forecast error | `Forecast-Revenue` |
| Forecast bias | Forecast bias pct | `(Forecast-Revenue)/Revenue` |
| Capital intensity | Capital purchases | `Capex` |
| Capital intensity | Capital intensity ratio | `Capex/Revenue` |
| Capital intensity | Cash reinvestment rate | `Capex/CashFromOperations` |
| Cash conversion | Operating cash margin | `CashFromOperations/Revenue` |
| Cash conversion | Free cash flow margin | `(CashFromOperations-Capex)/Revenue` |
| Cash conversion | Cash to operating income | `CashFromOperations/(Revenue-DirectCosts-Overhead)` |
| Labor productivity | Paid labor hours | `LaborHours` |
| Labor productivity | Revenue per paid hour | `Revenue/LaborHours` |
| Labor productivity | Operating income per paid hour | `(Revenue-DirectCosts-Overhead)/LaborHours` |

## Insurance Underwriting

Net-of-reinsurance property and casualty portfolio. Combined ratio adds loss and loss adjustment expense over earned premium to underwriting expense over written premium. Retention uses finalized eligible expiry cohorts.

| Tab | Measure | Formula |
| --- | --- | --- |
| Underwriting performance | Earned premium | `EarnedPremium` |
| Underwriting performance | Combined ratio | `LossAndLAE/EarnedPremium+Expenses/WrittenPremium` |
| Underwriting performance | Written premium | `WrittenPremium` |
| Loss and expense | Loss and LAE ratio | `LossAndLAE/EarnedPremium` |
| Loss and expense | Underwriting expense ratio | `Expenses/WrittenPremium` |
| Loss and expense | Incurred loss and LAE | `LossAndLAE` |
| Renewal cohort | Renewed policies | `Renewed` |
| Renewal cohort | Renewal retention | `Renewed/Eligible` |
| Renewal cohort | Eligible expirations | `Eligible` |
| Premium recognition | Written less earned | `WrittenPremium-EarnedPremium` |
| Premium recognition | Earned to written premium | `EarnedPremium/WrittenPremium` |
| Premium recognition | Earned premium per exposure | `EarnedPremium/Exposure` |
| Underwriting profit | Underwriting result | `EarnedPremium-LossAndLAE-Expenses` |
| Underwriting profit | Underwriting margin | `(EarnedPremium-LossAndLAE-Expenses)/EarnedPremium` |
| Underwriting profit | Underwriting expense dollars | `Expenses` |
| New business conversion | Quoted risks | `Quotes` |
| New business conversion | Bound policies | `Bound` |
| New business conversion | Quote to bind rate | `Bound/Quotes` |
| Acquisition economics | Acquisition expense | `Acquisition` |
| Acquisition economics | Cost per bound policy | `Acquisition/Bound` |
| Acquisition economics | Acquisition share of underwriting expense | `Acquisition/Expenses` |
| Exposure and frequency | Earned policy-years | `Exposure` |
| Exposure and frequency | Reported claims | `Claims` |
| Exposure and frequency | Claims per 100 policy-years | `100*Claims/Exposure` |
| Renewal attrition | Lost renewals | `Eligible-Renewed` |
| Renewal attrition | Nonrenewal rate | `(Eligible-Renewed)/Eligible` |
| Renewal attrition | Retained renewal premium | `RenewalPremium` |
| New premium mix | New business premium | `NewPremium` |
| New premium mix | New share of written premium | `NewPremium/WrittenPremium` |
| New premium mix | Premium per bound policy | `NewPremium/Bound` |

## Property Casualty Claims

Counts reflect opening and closure events in the reporting month. Severity uses cumulative paid amounts on claims closed in that month. Reopens are attributed to the original closure cohort after 30 days of observation.

| Tab | Measure | Formula |
| --- | --- | --- |
| Claim flow | New claims | `Opened` |
| Claim flow | Closures per new claim | `Closed/Opened` |
| Claim flow | Closed claims | `Closed` |
| Settlement performance | Paid severity on closures | `PaidOnClosed/Closed` |
| Settlement performance | Mean days to close | `ClosureDays/Closed` |
| Settlement performance | Paid on closures | `PaidOnClosed` |
| Closure quality | Reopened within 30 days | `Reopened` |
| Closure quality | Reopen rate | `Reopened/Closed` |
| Closure quality | Closed within 30 days | `ClosedWithin30` |
| Resolution speed | 30-day closure share | `ClosedWithin30/Closed` |
| Resolution speed | Closures over 30 days | `Closed-ClosedWithin30` |
| Resolution speed | Total closure days | `ClosureDays` |
| Intake triage | Assigned new claims | `Assigned` |
| Intake triage | Assigned within one day | `FastAssigned` |
| Intake triage | One-day assignment rate | `FastAssigned/Opened` |
| Litigation exposure | Litigated closures | `Litigated` |
| Litigation exposure | Litigation share | `Litigated/Closed` |
| Litigation exposure | Average litigated paid severity | `LitigatedPaid/Litigated` |
| Recovery operations | Recovery opportunities | `RecoveryCases` |
| Recovery operations | Successful recoveries | `RecoveredCases` |
| Recovery operations | Recovery success rate | `RecoveredCases/RecoveryCases` |
| Recovery dollars | Gross recovered | `RecoveredDollars` |
| Recovery dollars | Recovery costs | `RecoveryCost` |
| Recovery dollars | Net recovered | `RecoveredDollars-RecoveryCost` |
| Handling expense | Adjustment expense on closures | `Handling` |
| Handling expense | Handling cost per closure | `Handling/Closed` |
| Handling expense | Handling to indemnity | `Handling/PaidOnClosed` |
| Settlement disputes | Disputed closures | `Disputed` |
| Settlement disputes | Dispute rate | `Disputed/Closed` |
| Settlement disputes | Undisputed closures | `Closed-Disputed` |

## Healthcare Claims

Claim-header counts use the final adjudication month. Denied claims are fully denied. First-pass claims completed without manual rework. Plan share uses allowed amounts before member cost sharing.

| Tab | Measure | Formula |
| --- | --- | --- |
| Adjudication | Adjudicated claims | `Adjudicated` |
| Adjudication | Denial rate | `Denied/Adjudicated` |
| Adjudication | Fully denied claims | `Denied` |
| Payment mix | Plan paid amount | `PlanPaid` |
| Payment mix | Plan share of allowed | `PlanPaid/Allowed` |
| Payment mix | Total allowed amount | `Allowed` |
| Processing performance | Mean processing days | `ProcessingDays/Adjudicated` |
| Processing performance | First-pass rate | `FirstPass/Adjudicated` |
| Processing performance | First-pass completions | `FirstPass` |
| Denial mix | Authorization denials | `AuthDenials` |
| Denial mix | Authorization share of denials | `AuthDenials/Denied` |
| Denial mix | Other denials | `Denied-AuthDenials` |
| Cost sharing | Member liability | `Liability` |
| Cost sharing | Member share of allowed | `Liability/Allowed` |
| Cost sharing | Other payer liability | `Allowed-PlanPaid-Liability` |
| Unit economics | Payable claims | `Adjudicated-Denied` |
| Unit economics | Plan paid per payable claim | `PlanPaid/(Adjudicated-Denied)` |
| Unit economics | Allowed per payable claim | `Allowed/(Adjudicated-Denied)` |
| Rework load | Claims requiring rework | `Adjudicated-FirstPass` |
| Rework load | Rework rate | `(Adjudicated-FirstPass)/Adjudicated` |
| Rework load | Rework labor hours | `ReworkHours` |
| Appeal outcomes | Resolved appeals | `Appeals` |
| Appeal outcomes | Overturned appeals | `Overturned` |
| Appeal outcomes | Appeal overturn rate | `Overturned/Appeals` |
| Timely processing | Finalized within 30 days | `Timely` |
| Timely processing | 30-day processing rate | `Timely/Adjudicated` |
| Timely processing | Finalized after 30 days | `Adjudicated-Timely` |
| Payment accuracy | Audited paid claims | `Audited` |
| Payment accuracy | Payment errors found | `Errors` |
| Payment accuracy | Audited error rate | `Errors/Audited` |

## Medicare

Synthetic Medicare Advantage population with Part D coverage. Medical payments exclude pharmacy. Admissions and emergency department visits are per 1,000 member-months without annualization. Part D payments represent the plan portion.

| Tab | Measure | Formula |
| --- | --- | --- |
| Medicare Advantage cost | Medical plan payments | `PlanPaid` |
| Medicare Advantage cost | Medical paid PMPM | `PlanPaid/MemberMonths` |
| Medicare Advantage cost | Covered member-months | `MemberMonths` |
| Acute utilization | Admissions per 1000 member-months | `1000*Admissions/MemberMonths` |
| Acute utilization | ED visits per 1000 member-months | `1000*EDVisits/MemberMonths` |
| Acute utilization | Acute admissions | `Admissions` |
| Part D pharmacy | Part D plan paid per fill | `PartDPaid/Fills` |
| Part D pharmacy | Fills per member-month | `Fills/MemberMonths` |
| Part D pharmacy | Part D plan payments | `PartDPaid` |
| Total plan spending | Medical plus pharmacy payments | `PlanPaid+PartDPaid` |
| Total plan spending | Combined paid PMPM | `(PlanPaid+PartDPaid)/MemberMonths` |
| Total plan spending | Pharmacy share of paid | `PartDPaid/(PlanPaid+PartDPaid)` |
| Inpatient intensity | Inpatient days | `BedDays` |
| Inpatient intensity | Days per admission | `BedDays/Admissions` |
| Inpatient intensity | Inpatient days per 1000 member-months | `1000*BedDays/MemberMonths` |
| Emergency care | Emergency visits | `EDVisits` |
| Emergency care | ED visits leading to admission | `EDAdmits` |
| Emergency care | ED admission share | `EDAdmits/EDVisits` |
| Primary care access | Primary care visits | `PCVisits` |
| Primary care access | PC visits per 1000 member-months | `1000*PCVisits/MemberMonths` |
| Primary care access | Primary care paid per visit | `PCPaid/PCVisits` |
| Discharge follow-up | Eligible discharges | `Discharges` |
| Discharge follow-up | Follow-ups within seven days | `Followups` |
| Discharge follow-up | Seven-day follow-up share | `Followups/Discharges` |
| Generic dispensing | Part D fills | `Fills` |
| Generic dispensing | Generic fills | `Generics` |
| Generic dispensing | Generic dispensing rate | `Generics/Fills` |
| Specialty pharmacy | Specialty fills | `Specialty` |
| Specialty pharmacy | Specialty plan payments | `SpecPaid` |
| Specialty pharmacy | Specialty share of drug spend | `SpecPaid/PartDPaid` |

## Medicaid

Synthetic Medicaid managed-care population. Capitation is revenue to the plan. Eligibility groups are mutually exclusive per member-month. Encounter acceptance counts unique encounters accepted on first submission against all first submissions in the cohort.

| Tab | Measure | Formula |
| --- | --- | --- |
| Managed care funding | Capitation revenue | `Capitation` |
| Managed care funding | Capitation PMPM | `Capitation/MemberMonths` |
| Managed care funding | Covered member-months | `MemberMonths` |
| Service use | Medical paid PMPM | `PlanPaid/MemberMonths` |
| Service use | Visits per 1000 member-months | `1000*Visits/MemberMonths` |
| Service use | Medical plan payments | `PlanPaid` |
| Encounter acceptance | Submitted encounters | `Submitted` |
| Encounter acceptance | First submission acceptance | `Accepted/Submitted` |
| Encounter acceptance | Accepted first submissions | `Accepted` |
| Medical cost coverage | Capitation less medical payments | `Capitation-PlanPaid` |
| Medical cost coverage | Paid medical to capitation | `PlanPaid/Capitation` |
| Medical cost coverage | Funding less medical PMPM | `(Capitation-PlanPaid)/MemberMonths` |
| Encounter rework | Rejected first submissions | `Submitted-Accepted` |
| Encounter rework | First submission rejection rate | `(Submitted-Accepted)/Submitted` |
| Encounter rework | Submission volume per 1000 member-months | `1000*Submitted/MemberMonths` |
| Primary care | Primary care visits | `PrimaryVisits` |
| Primary care | Primary care share of visits | `PrimaryVisits/Visits` |
| Primary care | Primary visits per 1000 member-months | `1000*PrimaryVisits/MemberMonths` |
| Behavioral health | Behavioral visits | `BHVisits` |
| Behavioral health | Behavioral visit share | `BHVisits/Visits` |
| Behavioral health | Behavioral paid per visit | `BHPaid/BHVisits` |
| Transportation access | Approved rides | `Rides` |
| Transportation access | Completed rides | `CompletedRides` |
| Transportation access | Ride completion rate | `CompletedRides/Rides` |
| Eligibility renewal | Renewals due | `Due` |
| Eligibility renewal | Coverage renewed | `Renewed` |
| Eligibility renewal | Cohort renewal rate | `Renewed/Due` |
| Care coordination | Referrals issued | `Referrals` |
| Care coordination | Referrals completed within 30 days | `Finished` |
| Care coordination | 30-day referral completion | `Finished/Referrals` |
