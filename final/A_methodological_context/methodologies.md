# Методологии

Добавьте в этот файл не менее трёх карточек методов. Каждая карточка должна находиться между маркерами `METHOD_START` и `METHOD_END`.

## Пример: CUPED

Карточка ниже показывает формат и ожидаемый уровень детализации. Она находится вне маркеров ответа, поэтому не учитывается при подсчёте методов.

```yaml
name: CUPED

description: >
  CUPED is used in randomized A/B tests to measure the effect of product
  rollouts on service metrics such as conversion, orders, revenue,
  retention, and user activity. It uses pre-experiment data to reduce
  metric noise and improve the precision of the estimated effect.

goal: >
  Reduce the variance of the treatment effect estimate and increase
  experiment sensitivity without increasing the sample size.

use_when:
  - The experiment is randomized.
  - The same units are observed before and during the experiment.
  - The pre-experiment metric is correlated with the target metric.

do_not_use_when:
  - Randomization is absent or broken.
  - The covariate is affected by the treatment.
  - Historical data is unavailable for most experimental units.
  - Network interference invalidates the A/B test design.

required_data:
  - experiment_unit_id
  - treatment_assignment
  - outcome_metric
  - pre_experiment_metric

procedure:
  - Estimate theta using the covariance between the outcome and pre-experiment metric.
  - Adjust the outcome using the pre-experiment metric.
  - Estimate the treatment effect using the adjusted outcome.
  - Compare confidence intervals before and after adjustment.

checks:
  - Validate randomization and check for sample-ratio mismatch.
  - Confirm that the covariate was measured before the rollout.
  - Check the correlation between the covariate and target metric.
  - Report confidence intervals and variance reduction.

sources:
  - https://arxiv.org/abs/2606.18750
  - https://habr.com/ru/companies/X5Tech/articles/780270/
```

## Ваш ответ

Скопируйте блок ниже необходимое количество раз и заполните его. Проверяются только карточки между маркерами `METHOD_START` и `METHOD_END`.

<!-- METHOD_START -->

## Metric decomposition (driver tree, funnel and mix/rate decomposition)

```yaml
name: Metric decomposition (driver tree, funnel and mix/rate decomposition)

description: >
  Diagnostic method that explains a change in a top-level metric by splitting it
  into exact components and quantifying the contribution of each one. Multiplicative
  drivers (active users x orders per user, new vs returning users, conversion at every
  funnel stage, share of orders not cancelled) and additive segments (regions, cities,
  acquisition channels, user cohorts) are decomposed so that the contributions sum
  exactly to the total change. Typical case is the ~18% drop in weekly completed orders
  in Yandex Lavka, where several changes (marketing, delivery fee, checkout UI,
  assortment rules) overlapped and no experiment was run. The method is descriptive,
  not causal: it shows where the drop happened and which components moved, and ranks
  hypotheses for follow-up causal analysis.

goal: >
  Attribute the total change of the metric between a seasonally comparable baseline
  and the analysis period to specific components and segments, separate composition
  (mix) effects from within-segment behaviour (rate) effects, and produce a ranked list
  of hypotheses (acquisition vs retention vs funnel conversion vs assortment, fee or
  operations) that should be tested first, so that budget is not spent on the wrong lever.

use_when:
  - The metric can be written as an exact identity of components, e.g. Completed orders = Active users x Orders per active user, and Orders = App opens x CR(open to cart) x CR(cart to checkout) x CR(checkout to payment) x (1 - cancellation rate).
  - Component metrics are available for the baseline and the analysis period with the same definitions and granularity (week x region x new/returning x channel).
  - There is no experiment, several changes overlapped, and the first need is to localize the change (where, in which component, since when) before choosing a causal method.
  - The change is large and persistent (several weeks), not a one-week anomaly.

do_not_use_when:
  - Key assumption violated - the decomposition is an accounting identity and assumes components can be read separately, but components are interdependent (a higher delivery fee lowers both checkout conversion and order frequency), so contributions must never be reported as causal effects of specific launches.
  - Metric definitions, event tracking or funnel logging changed between periods (for example a new checkout UI changed how events are logged), so components are not comparable.
  - The baseline ignores seasonality and holidays - comparing with the previous 6 weeks instead of the same weeks a year earlier or a seasonally adjusted baseline attributes seasonality to product components.
  - Segments are so small that contributions are dominated by noise, or the result depends on the order of factors (sequential decomposition) - use symmetric Shapley or log-mean attribution instead.

required_data:
  - Unit of observation - week x region/city x user type (new/returning) x acquisition channel; user-level or store-level data for bootstrap.
  - Period - at least two years of weekly history (to build a same-weeks-last-year baseline), the 6+ weeks before the drop and the 6 weeks of the drop.
  - Fields completed_orders, placed_orders, cancelled_orders, active_users, new_users, returning_users, orders_per_active_user, cohort retention by acquisition week.
  - Funnel fields app_opens, sessions_with_cart, checkouts_started, payments, completed_orders per week x segment.
  - Drivers assortment_availability (share of SKUs in stock), delivery_fee, darkstore capacity and slot limits, cancellation reasons.
  - Calendar of product and marketing launches with dates and affected regions, plus a holiday calendar.

procedure:
  - Fix the metric definition, the analysis window (6 weeks of the drop) and two baselines - the 6 weeks before the drop and the same 6 weeks a year earlier (seasonally comparable).
  - Build the driver tree - Orders = sum over segments of Users_s x Frequency_s; Users = New + Returning; Placed orders = App opens x product of stage conversions; Completed = Placed x (1 - cancel rate).
  - For each multiplicative identity compute log contributions - delta ln(Orders) = sum of delta ln(factor_i); convert each term into orders lost so that contributions add up to the total change.
  - For each segment split (region, channel, new/returning) decompose the change into mix effect (change in segment shares) and rate effect (change inside the segment) with the symmetric Kitagawa / Das Gupta formula.
  - Repeat the decomposition by region and by week to see where and when each component started to move, and align these dates with the launch calendar (delivery fee, checkout UI, assortment rules, campaigns).
  - Rank components and segments by contribution in absolute orders, map each to a hypothesis (acquisition, retention, conversion at a specific stage, assortment, cancellations, darkstore operations).
  - Hand the top hypotheses to causal methods - DiD on regions with different launch dates, interrupted time series, or targeted experiments.

checks:
  - Data quality - contributions reconcile exactly to the total change, no missing regions or weeks, event logging and metric definitions did not change at the start of the drop.
  - Seasonality check - repeat the decomposition year over year (same weeks a year earlier) and on seasonally adjusted series; components that disappear after adjustment are seasonal.
  - Timing check - a component that started to fall before a launch cannot be explained by that launch.
  - Robustness - vary the baseline window and segment granularity, compare symmetric vs sequential decomposition, results should keep the same ranking.
  - Uncertainty - bootstrap over users or darkstores to get confidence intervals for every contribution and flag contributions that are within noise.

sources:
  - https://www.census.gov/library/publications/1993/demo/p23-186.html
  - https://doi.org/10.2307/2060493
```

<!-- METHOD_END -->

<!-- METHOD_START -->

## Seasonal-trend decomposition and change-point detection

```yaml
name: Seasonal-trend decomposition (STL) and change-point detection

description: >
  Time-series diagnostic that removes weekly and annual seasonality and holiday effects
  from a metric (STL, or regression with Fourier terms and holiday dummies) and then
  detects structural breaks in the level or trend of the seasonally adjusted series,
  separately for each region or segment. In the Yandex Lavka case it separates a seasonal
  dip from a structural decline and shows that the drop started on different dates in
  different regions, which can be matched with the launch calendar. In the Yandex Music
  case it is the first diagnostic before a causal estimate (is the post-launch growth
  outside normal seasonal variation, and did the break happen on the launch date or on a
  campaign or release date).

goal: >
  Separate seasonality, trend and noise, measure whether the observed change exceeds the
  normal seasonal range, and estimate break dates per region or segment so that each
  break can be linked to a dated event (launch, campaign, holiday, data incident).

use_when:
  - There is a long regular history covering at least two full seasonal cycles (two years of weekly data, or 18+ months of daily data for weekly seasonality).
  - The question is whether and when the metric deviated from its seasonal norm, and several overlapping events with known dates are candidate explanations.
  - The change started at different times in different regions, so per-series break dates help to attribute it.

do_not_use_when:
  - Key assumption violated - the method assumes the seasonal pattern is stable and the pre-break period represents normal behaviour; if seasonality itself shifted (moving holidays, structural growth, changed user mix), the adjusted series shows false breaks.
  - The series is shorter than two seasonal cycles, so annual seasonality cannot be estimated.
  - A causal effect of a specific launch is required - change points give timing, not causation, and events with the same date cannot be separated.
  - Segments are small and noisy, so false change points dominate.

required_data:
  - Unit of observation - region (or city, segment) x week for Lavka, all users (or segment) x day for Music.
  - Period - at least 2 years of weekly data or 18 months of daily data before the period under analysis.
  - Fields - metric value (completed orders, active users, conversion, listening time), date, region/segment id.
  - Holiday calendar, launch and campaign calendar with dates and regions, log of known data incidents (tracking outages, definition changes).

procedure:
  - Aggregate the metric to region x week (or day), take logs if seasonality is multiplicative, flag known data incidents.
  - Fit STL with robust option (period 52 for weekly data, 7 and 365 for daily data via MSTL) or a regression with Fourier terms and holiday dummies on the pre-period.
  - Obtain the seasonally adjusted series and the residuals, compare the current values with the seasonal expectation and its prediction interval, compute the deviation in percent.
  - Run change-point detection (PELT or binary segmentation with a BIC-type penalty, or Bayesian online change-point detection) on the seasonally adjusted series of every region.
  - Build a table of break dates by region and align it with the launch calendar; launches whose dates coincide with breaks only in the regions where they were rolled out become priority hypotheses.
  - Report the size of the deviation from the seasonal norm, break dates with uncertainty, and the list of regions where the change is confirmed.

checks:
  - Residual diagnostics - no remaining weekly or annual autocorrelation in the residuals (ACF), residuals roughly stationary before the break.
  - Backtest - run the same procedure on the previous year; false change points in periods without known events should be rare.
  - Sensitivity - break dates and deviations stay stable (within one period) when the penalty, the STL window and the robust option are changed.
  - Uncertainty - prediction intervals for the seasonal norm and bootstrap confidence intervals for break dates.
  - Data quality - check that breaks do not coincide with tracking or definition changes.

sources:
  - https://otexts.com/fpp3/stl.html
  - https://arxiv.org/abs/1801.00718
```

<!-- METHOD_END -->

<!-- METHOD_START -->

## Switchback experiment

```yaml
name: Switchback experiment (randomization over zone x time intervals)

description: >
  Randomized experiment for two-sided marketplaces with interference. Instead of
  randomizing individual orders, the whole delivery zone is switched between the old
  and the new algorithm in short time intervals (for example 30-60 minutes), so all
  orders and all couriers in one zone-interval work under the same algorithm. In the
  Yandex Eda dispatch case order-level randomization is biased, because a courier
  assigned under one arm becomes unavailable to orders of the other arm and batching
  changes supply for neighbouring orders; switchback keeps the whole local market in one
  arm and measures the system-level effect.

goal: >
  Estimate the total effect of the new dispatch and batching algorithm on delivery time,
  cancellations, completed orders and courier efficiency (orders per courier-hour, idle
  mileage), including spillovers inside the zone, with valid inference for clustered
  and autocorrelated data, and decide on rollout with explicit guardrails on customer
  experience.

use_when:
  - The treatment acts on a shared resource pool (couriers), so orders inside the same zone and time interfere with each other and order-level SUTVA is violated.
  - The algorithm can be switched quickly per zone and the system forgets its state quickly (carryover is shorter than the interval length).
  - Metrics are available at 30-minute resolution and there are many zone-interval units across hours and weekdays.

do_not_use_when:
  - Key assumption violated - no carryover beyond the burn-in and no interference between zones; if courier repositioning after the previous interval, batched orders still in flight, or couriers moving to neighbouring zones carry the effect over, estimates are biased.
  - The effect of interest is long-term (courier learning, courier earnings and churn, user retention) - switchback measures short-term effects only, because participants experience both arms.
  - Couriers or users notice the switching and change behaviour strategically.
  - There are too few zones or too strong time-of-day variation to reach the required power.

required_data:
  - Unit of randomization and analysis - zone x time interval (30 or 60 minutes); orders are attributed to the interval in which they were created.
  - Period - 2-4 weeks covering all weekdays and hours, plus 4-8 weeks of history for power calculation and covariates.
  - Assignment log - zone_id, interval_start, arm.
  - Order fields - order_id, created_at, zone_id, assignment and batching events, courier_id, pickup and delivery timestamps, delivery_time, cancelled flag and reason, completed flag.
  - Courier fields per zone x interval - active couriers, busy and idle time, idle km, orders per courier-hour.
  - Historical demand and supply per zone x interval for stratification and CUPED covariates.

procedure:
  - Define the primary metrics (completed orders, orders per courier-hour, idle mileage) and guardrails (delivery time P50 and P90, share of late orders, cancellation rate), and the minimum effect that matters.
  - Choose the interval length longer than the typical carryover (order lifecycle of about 40-60 minutes) and a burn-in at the start of every interval that is excluded from analysis.
  - Randomize the arm for every zone x interval, stratified by zone, hour of day and weekday (or use a design optimized for carryover, Bojinov et al.).
  - Run A/A switchbacks and power simulations on historical zone-interval data to choose duration.
  - Run the experiment for at least two full weeks with assignment logging.
  - Aggregate metrics to zone x interval, exclude burn-in, estimate the effect with a regression of the metric on the treatment flag with zone and hour-of-week fixed effects, optionally with a CUPED covariate from the same zone-slot history.
  - Compute inference with standard errors clustered by zone-day or with a randomization (permutation) test over the assignment schedule.
  - Decide using the trade-off between efficiency gains and guardrail metrics.

checks:
  - Assumption check - A/A switchback on historical data gives the nominal false positive rate, assignment is balanced across hours, weekdays and zones (no sample ratio mismatch).
  - Carryover check - add the previous interval's assignment as a regressor and vary burn-in length; the estimate should stabilize and the lag term should be close to zero.
  - Spillover check - compare effects for orders near zone boundaries and in the interior.
  - Robustness - effects by peak vs off-peak and by demand level, different interval lengths in sensitivity analysis.
  - Uncertainty - permutation-based confidence intervals compared with cluster-robust intervals.

sources:
  - https://arxiv.org/abs/2009.00148
  - https://careersatdoordash.com/blog/switchback-tests-and-randomized-experimentation-under-network-effects-at-doordash/
```

<!-- METHOD_END -->

<!-- METHOD_START -->

## Cluster-randomized (geo) experiment

```yaml
name: Cluster-randomized experiment (geo or zone-level randomization)

description: >
  Randomized experiment where whole clusters - groups of delivery zones or cities that
  share couriers - are assigned to the new or the old algorithm for the entire experiment
  period. Clusters are built so that most interactions (courier movements, demand
  reallocation) stay inside a cluster. In the Yandex Eda case it complements a switchback
  when the effect develops over days (courier positioning, utilization, courier earnings
  and churn, user retention after slower deliveries) and cannot be captured by short
  alternating intervals.

goal: >
  Estimate the total effect of the treatment including interference inside clusters and
  longer-term behavioural responses of couriers and users, without contamination between
  arms, using cluster-level inference that accounts for the small number of clusters.

use_when:
  - Interference is mostly local, so clusters can be built with few cross-cluster courier trips and orders.
  - The effect needs a persistent treatment over days or weeks (learning, positioning, retention).
  - There are enough clusters (dozens) and pre-period data to pair or stratify them.

do_not_use_when:
  - Key assumption violated - no interference between clusters; if couriers or demand move between treatment and control clusters (adjacent zones sharing couriers), the difference is biased, so buffer zones or larger clusters are needed.
  - Only a handful of clusters is available - variance is high and imbalance likely; switchback or synthetic control may be better.
  - Strong cluster-level shocks (weather, local events, restaurant openings) during the experiment are not balanced between arms.
  - The business cannot expose whole cities to a risky algorithm for weeks.

required_data:
  - Unit of randomization - cluster (group of zones or city); unit of analysis - cluster x day.
  - Period - 4-8 weeks of pre-period for clustering, pairing and CUPED, 3-6 weeks of experiment.
  - Fields - cluster_id, arm, cluster attributes (orders, active couriers, restaurants, area).
  - Outcome metrics per cluster x day - delivery time (P50, P90), cancellations, completed orders, orders per courier-hour, idle mileage, courier earnings, courier and user retention.
  - Courier movement data (trips crossing cluster borders) to build clusters and measure contamination.

procedure:
  - Build clusters from the courier movement graph (graph partitioning) so that most courier trips stay inside a cluster; add buffer zones between arms if needed.
  - Pair or stratify clusters on pre-period metrics (demand, supply, delivery time) and randomize within pairs.
  - Estimate power by simulation on historical cluster-day data, taking into account intra-cluster correlation (design effect).
  - Run the experiment and log assignment, exceptions and incidents.
  - Estimate the effect at cluster level - difference in cluster-level metrics with pre-period adjustment (CUPED or DiD with the pre-period), with weights (per order or per cluster) fixed in advance.
  - Compute inference with randomization inference over pairs or with cluster-robust errors with small-sample correction (CR2, wild cluster bootstrap).
  - Measure contamination (share of couriers and orders crossing arms) and report effects for interior and boundary areas.

checks:
  - Assumption check - pre-period balance and A/A test on historical data; no sample ratio mismatch in orders or couriers per arm caused by migration of couriers to treatment clusters.
  - Contamination check - share of cross-arm courier trips is small; results hold when boundary clusters are excluded.
  - Robustness - leave-one-cluster-out estimates, alternative weighting (per order vs per cluster).
  - Uncertainty - randomization inference confidence intervals compared with wild cluster bootstrap.

sources:
  - https://arxiv.org/abs/1305.6979
  - https://careersatdoordash.com/blog/switchback-tests-and-randomized-experimentation-under-network-effects-at-doordash/
```

<!-- METHOD_END -->

<!-- METHOD_START -->

## Difference-in-differences with staggered adoption (event study)

```yaml
name: Difference-in-differences with staggered adoption (event study)

description: >
  Quasi-experimental method for changes that were rolled out to some units without
  randomization, when an A/B test was not run and cannot be run retroactively. A simple
  before/after comparison mixes the effect with trend and seasonality, and a simple
  comparison of treated and untreated units mixes it with their initial differences.
  DiD removes both by comparing the change in treated units after launch with the change
  in comparable untreated (never-treated or not-yet-treated) units over the same
  calendar weeks. Heterogeneity-robust estimators (Callaway-Sant'Anna, Sun-Abraham,
  imputation) handle launch dates that differ between units. Typical case is Yandex
  Market, where the delivery price was raised in seven purposefully selected regions
  with different launch dates.

goal: >
  Estimate the causal effect of the change on the treated regions (ATT) for orders, GMV,
  delivery revenue, logistics cost and margin, with week-by-week dynamics since launch,
  and answer the business question - does the extra delivery revenue compensate the lost
  orders, should the new price be kept, stopped or expanded, and what can and cannot be
  concluded about other regions.

use_when:
  - A change was applied to some units (regions) at known dates without randomization, and other units stayed untreated or were treated later, so a comparison group exists.
  - Panel data unit x week is available before and after each launch; launch dates may differ between units (staggered adoption), which is handled by cohort-specific (group-time) estimators.
  - Treated units may differ from the others in level, trend and seasonality because they were chosen on purpose - the design removes these differences with seasonal (year-over-year) differencing, covariates and matched or reweighted comparison units, and the remaining pre-launch dynamics are checked with an event study.
  - The number of treated units may be small (a handful of regions) if inference uses randomization inference or wild cluster bootstrap instead of asymptotic standard errors.

do_not_use_when:
  - Key assumption violated - parallel trends. The method assumes that without the change treated and comparison units would have moved in parallel (after seasonal adjustment and conditioning on covariates). If pre-launch lead coefficients stay non-zero for every reasonable comparison group, the estimate is biased - use synthetic control instead or report the result only as a hypothesis.
  - Anticipation - units reacted before the official launch date (the change was announced in advance), so the pre-period is contaminated.
  - Spillovers - the treatment changes outcomes of comparison units (demand or logistics capacity moves to neighbouring regions), so they no longer show the no-treatment path.
  - Another change (marketing campaign, competitor entry, assortment or logistics change) hit only the treated units in the same weeks - its effect cannot be separated from the treatment.
  - There are no untreated or not-yet-treated units or no pre-launch data (the change was launched everywhere at once) - use interrupted time series instead.
  - The estimate is needed for units unlike the treated ones - DiD gives the effect on the treated (ATT), not a forecast for regions with different logistics cost, income or competition; transfer needs a heterogeneity analysis and a randomized geo rollout.

required_data:
  - Unit of observation - region x week.
  - Period - at least 26-52 weeks before the earliest launch (to see pre-trends and seasonality) and all weeks after launch.
  - Fields - region_id, treated flag, launch week per region (cohort), delivery price actually paid.
  - Outcomes - orders, GMV, delivery revenue, logistics cost per order, contribution margin; secondary - conversion, basket size, order frequency.
  - Unit economics per region x week - marketplace commission (take rate) on GMV, delivery subsidies and promo costs, share of courier vs pickup-point orders, so that margin includes the commission lost with cancelled orders.
  - Same weeks of the previous year for all regions, to remove region-specific seasonality.
  - Covariates - audience income, logistics density, assortment, delivery time, competitor presence, used to select comparable control regions and for conditional parallel trends.

procedure:
  - Choose the comparison - never-treated and not-yet-treated regions; because the treated regions were selected on purpose, restrict or reweight the comparison group to regions similar in the selection variables and in pre-launch dynamics (matched comparison regions, synthetic control). A plain before/after or treated-versus-all-others comparison is not a valid estimate.
  - Define outcomes (logs or per-capita) and cohorts by launch week.
  - Plot raw trends for treated and control regions and estimate an event study with leads and lags to inspect pre-trends.
  - Estimate group-time effects ATT(g,t) with the Callaway-Sant'Anna doubly robust estimator with covariates, aggregate them into event-time dynamics and an overall ATT, separately for each outcome. Do not use the classic two-way fixed effects regression as the main estimator - with different launch dates and heterogeneous effects it uses already-treated regions as controls (negative weights).
  - Handle different regional trends and seasonality - use year-over-year outcomes (this week vs the same week last year) or a triple difference (treated vs control x this year vs last year); region-specific linear trends as a sensitivity analysis.
  - Compute the business result - change in margin = change in delivery revenue + change in GMV x take rate - change in logistics cost and delivery subsidies; derive the implied price elasticity of orders and the break-even elasticity at which extra delivery revenue exactly offsets the lost orders.
  - Estimate heterogeneity by region characteristics (income, logistics density) to judge transferability to other regions.
  - Compute uncertainty with wild cluster bootstrap by region and randomization inference (permuting treatment status across regions) - with a handful of treated regions asymptotic cluster-robust errors are unreliable.
  - State the conclusion - if leads are flat, placebos show nothing and estimates agree across comparison groups and with synthetic control, report a causal effect for the treated regions with its interval; otherwise report it as a hypothesis and name the assumption that failed. The raw before/after change is never reported as the effect.
  - Decide - keep the new price if the confidence interval of the margin effect is above zero and the order loss stays within an agreed guardrail; stop (roll back) if the margin interval is below zero; if the interval contains zero, keep measuring or roll back in part of the regions to get more variation; decide per region where the heterogeneity is large.
  - Expansion - do not extrapolate; roll out to new regions as a randomized geo experiment (randomly chosen regions within strata of last-mile cost get the new price, matched controls do not) to measure the effect where it will be applied.

checks:
  - Pre-trend check - lead coefficients jointly close to zero; HonestDiD sensitivity shows how large a violation of parallel trends would overturn the conclusion.
  - Placebo - fake launch dates in the pre-period and placebo outcomes that the delivery price cannot affect.
  - Robustness - alternative control groups (never-treated only, matched regions), with and without covariates, excluding neighbouring regions (spillovers), leave-one-treated-region-out.
  - Uncertainty - region-clustered bootstrap confidence intervals and randomization-inference p-values, because the number of treated regions is small.
  - Concurrent events - check the calendar of campaigns, competitor and logistics changes for events that hit only treated or only comparison regions in the launch weeks.
  - Data and substitution checks - the delivery price actually paid changed only in treated regions from their launch dates; no shift of orders to pickup points or to neighbouring regions (cross-region orders, delivery-method mix); margin components reconcile with finance data.

sources:
  - https://arxiv.org/abs/1803.09015
  - https://arxiv.org/abs/2201.01194
```

<!-- METHOD_END -->

<!-- METHOD_START -->

## Synthetic control (augmented SCM, synthetic DiD)

```yaml
name: Synthetic control method (with augmented SCM and synthetic DiD extensions)

description: >
  For every treated unit the method builds a weighted combination of untreated units
  (donor pool) that reproduces the treated unit's outcome trajectory and characteristics
  before the launch; the gap between the treated unit and its synthetic copy after the
  launch is the effect. It fits situations with few treated units that were selected
  non-randomly and have their own trends, such as the seven Yandex Market regions with a
  higher delivery price. Augmented SCM and synthetic difference-in-differences relax the
  requirement of a perfect pre-period fit.

goal: >
  Estimate the effect separately for each treated region and pooled across regions when
  a simple average of control regions does not satisfy parallel trends, to understand
  heterogeneity and whether the result can be transferred to other regions.

use_when:
  - A few units (one to a dozen regions) were treated, they were chosen on purpose and differ from the average untreated unit in level, trend or seasonality, so a simple control group does not satisfy parallel trends.
  - Many untreated units are available as donors, and each treated unit has a pre-launch history long enough to fit and validate the weights (ideally a full seasonal cycle of weekly data).
  - Launch dates are known and may differ between treated units - each unit gets its own synthetic control fitted on its own pre-period, and effects are aligned in event time.

do_not_use_when:
  - Key assumption violated - the synthetic control that tracked the treated region before launch would keep tracking it without the treatment; region-specific shocks after the launch or a changed relationship between regions bias the estimate.
  - No weighted combination of donors reproduces the treated unit before launch even with augmented SCM or synthetic DiD (the unit is outside the range of the donors) - the pre-period fit is poor and no causal conclusion should be drawn.
  - Donor regions are affected by the treatment (spillovers) or had their own interventions in the post-period.
  - The pre-launch history is too short or too noisy to fit and validate the weights (only a handful of pre-period weeks).

required_data:
  - Unit of observation - region x week.
  - Period - all available weeks before each region's launch (ideally 52 or more to cover annual seasonality) and all weeks after it.
  - Outcomes - orders, GMV, delivery revenue, margin, logistics cost per order.
  - Predictors - audience characteristics, logistics density, assortment, delivery times, pre-period averages of outcomes.
  - Donor pool list with exclusion flags for regions with their own changes or bordering treated regions.

procedure:
  - Define the donor pool, excluding regions with other changes and neighbours of treated regions.
  - For each treated region estimate donor weights on the pre-period using the outcome trajectory and predictors (deseasonalized series or seasonal lags included).
  - Assess pre-period fit with RMSPE; if the fit is poor, use augmented SCM (ridge bias correction) or synthetic DiD.
  - Compute weekly effects as treated minus synthetic after launch, align regions in event time and aggregate them.
  - Run in-space placebos (apply the method to every donor), compute the post/pre RMSPE ratio and permutation p-values; optionally conformal confidence intervals.
  - Translate the effects into the margin trade-off (delivery revenue gain vs lost orders and GMV).
  - Use the per-region effects for the decision - keep the price in regions where the margin effect is clearly positive, roll it back where it is negative, and explain differences by region characteristics (last-mile cost, income, competitors) to choose which other regions are candidates for a randomized geo test.

checks:
  - Assumption check - pre-period fit quality (RMSPE, visual) and holdout validation - fit on the early pre-period and predict the last 8-12 pre-period weeks.
  - Placebo - in-time placebo with a fake launch date and in-space placebo on donors.
  - Robustness - leave-one-donor-out for donors with large weights, alternative predictor sets, comparison with the staggered DiD estimate.
  - Uncertainty - placebo (permutation) distribution of effects and conformal intervals.

sources:
  - https://www.aeaweb.org/articles?id=10.1257/jel.20191450
  - https://arxiv.org/abs/1811.04170
  - https://arxiv.org/abs/1812.09970
```

<!-- METHOD_END -->

<!-- METHOD_START -->

## Matched comparison regions with difference-in-differences (covariate balancing)

```yaml
name: Matched comparison regions with difference-in-differences (propensity / covariate balancing)

description: >
  Design-stage method for interventions that were targeted at purposefully selected
  units. Before estimating the effect, every treated unit gets comparison units that were
  similar to it before the launch - in the characteristics that drove the selection and
  in the pre-period level, trend and seasonality of the outcomes - using propensity
  score, Mahalanobis or coarsened exact matching, or entropy balancing weights. The
  effect is then estimated by difference-in-differences on the matched sample. Typical
  case is Yandex Market, where the delivery price was raised in seven regions chosen
  because of high last-mile cost, so a plain comparison with all other regions confuses
  the price effect with initial differences between regions.

goal: >
  Remove the selection bias caused by the non-random choice of regions, so that
  treated and comparison regions are balanced on last-mile cost, income, logistics
  density, assortment and pre-period dynamics; estimate the effect of the price change
  on orders, GMV, delivery revenue and margin for the treated regions, and show which
  untreated regions are similar enough for the result to be transferred to them.

use_when:
  - Treatment was assigned by a known rule or by judgement based on observable characteristics (for example logistics cost), and these selection variables are measured for treated and untreated units.
  - There is a pool of untreated units large enough to find close matches, and a pre-period long enough (at least a year of weekly data) to match on trends and seasonality.
  - Treated and untreated units differ in levels or trends before the launch, so a simple DiD over all regions fails the pre-trend check.

do_not_use_when:
  - Key assumption violated - selection on observables (conditional parallel trends); if regions were chosen because of unobserved factors that also drive future orders (a planned local competitor entry, expected logistics changes), matching cannot remove the bias.
  - No overlap - no untreated units have values of the selection variables close to the treated ones, so balance cannot be reached; matched estimates then extrapolate - use synthetic control or restrict the conclusion to the treated units that can be matched.
  - Matching on post-launch variables or on outcomes affected by the treatment, which introduces bias.
  - Very few candidate regions - matching discards most of the data and leaves too little power.

required_data:
  - Unit of observation - region x week; unit of matching - region.
  - Period - 52+ weeks before the earliest launch for matching and pre-trend checks, plus all weeks after each region's launch date.
  - Selection variables - last-mile logistics cost per order, delivery price before the change, distance to warehouses, logistics density.
  - Region characteristics - audience income, population, share of pickup points, assortment breadth, delivery time, competitor presence.
  - Pre-period outcomes - orders, GMV, delivery revenue, margin, their trend and seasonal profile; launch week per treated region.

procedure:
  - List the variables that drove the selection of the seven regions and the outcomes' pre-period dynamics; exclude neighbouring regions that may receive spillover demand.
  - Estimate the propensity of being selected from pre-launch characteristics, or compute balancing weights (entropy balancing) directly on these characteristics and pre-period outcomes.
  - Match each treated region to 2-5 comparison regions (nearest neighbour with caliper, with replacement), or apply the weights; check overlap of propensity scores.
  - Check balance - standardized mean differences of every covariate and pre-period outcome below 0.1, similar pre-period trends and seasonal profiles.
  - Estimate the effect by event-study DiD on the matched sample, aligning each treated region with its matches at its own launch date (stacked DiD), for orders, GMV, delivery revenue, logistics cost and margin.
  - Compute uncertainty with a bootstrap that repeats matching and estimation, or randomization inference over treated regions.
  - Compare with the unmatched DiD and synthetic control estimates and use the propensity model to list untreated regions with similar characteristics as candidates for expansion through a randomized geo test.

checks:
  - Assumption check - covariate balance table before and after matching, overlap of propensity scores, flat pre-trends (leads near zero) on the matched sample.
  - Placebo - fake launch dates in the pre-period and a placebo outcome that delivery price cannot affect.
  - Robustness - different matching methods, calipers and numbers of matches, adding or removing covariates, leave-one-treated-region-out; sensitivity to hidden bias (Rosenbaum bounds).
  - Uncertainty - bootstrap confidence intervals that include the matching step, report the effective number of comparison regions.

sources:
  - https://doi.org/10.1093/pan/mpr025
  - https://doi.org/10.1214/09-STS313
```

<!-- METHOD_END -->

<!-- METHOD_START -->

## Interrupted time series / Bayesian structural time series (CausalImpact)

```yaml
name: Interrupted time series and Bayesian structural time series (CausalImpact)

description: >
  Estimates the effect of an intervention that hit all users on a single date when no
  control group exists. A model of the pre-launch series (trend, weekly and annual
  seasonality, holidays, known events such as releases and marketing campaigns, and
  control series not affected by the change) is fitted on the pre-period and used to
  forecast the counterfactual after the launch; the difference between actual and
  forecast is the effect. Typical case is the new recommendation algorithm in Yandex
  Music launched for all users at once, while a large advertising campaign ran and
  popular albums were released. The same model is used per region when only a few
  regions are treated, as in the Yandex Market delivery price case - untreated regions
  serve as control series, and each treated region gets its own counterfactual.

goal: >
  Estimate the change in listening time, tracks played, retention and subscription
  conversion attributable to the new algorithm, net of trend, seasonality and other
  dated events, with credible intervals, and decide whether to keep the algorithm or
  roll back (or run a reverse holdout if the result is ambiguous).

use_when:
  - The intervention has a single sharp date and affects all users, and a long pre-period (18 months of daily data) with stable patterns is available.
  - There are control series that predict the outcome but are not affected by the intervention (listening from search and own library, surfaces without the new ranking, installs from channels not used by the campaign), and other events are known and dated.
  - The effect is expected to appear immediately or with a known ramp-up.
  - A few units are treated at different dates (regions with a new delivery price) and many untreated units can serve as control series; the model is fitted per treated unit at its own launch date.

do_not_use_when:
  - Key assumption violated - without the launch the pre-period model (trend, seasonality and relation to control series) would have continued to hold, and control series are not affected by the algorithm; an unmodelled concurrent shock (the advertising campaign, popular releases) or a covariate affected by recommendations biases the estimate.
  - A concurrent event starts on the same day and affects the same metrics, so the effects are not separable - only bounds can be reported.
  - The post-period is long - forecast uncertainty grows, and long-term retention and subscription effects become weakly identified after several weeks.
  - The effect emerges slowly or the rollout was gradual without a clear date.

required_data:
  - Unit of observation - day x all users, optionally day x segment (new vs existing users, platform, region, campaign-exposed vs not exposed).
  - Period - 18 months of daily data before launch (two weekly and at least one annual cycle) and 4-8 weeks after.
  - Outcomes - listening time per DAU, tracks per user, D1/D7/D30 retention by cohort, subscription conversion.
  - Event calendar - release dates and popularity, marketing campaigns (dates, regions, channels, spend or reach), holidays.
  - Control series unaffected by recommendations - listening from search and own library, organic installs, metrics of segments not exposed to the change if any.

procedure:
  - Define outcomes, pre- and post-windows, and exclude transition days around the launch.
  - Specify the model - BSTS with local linear trend, weekly and annual seasonality and regression on holiday, release and campaign regressors and unaffected control series (alternatively segmented ITS regression with Fourier terms and ARIMA errors).
  - Fit on the pre-period only and validate on a holdout part of the pre-period.
  - Forecast the counterfactual for the post-period and compute the pointwise, cumulative and average effect with posterior intervals.
  - Separate concurrent events - include campaign reach and release dummies as regressors and compare segments or regions not reached by the campaign, and listening surfaces without recommendations vs with recommendations.
  - For retention and subscriptions compare cohorts acquired before and after the launch against the same seasonal weeks a year earlier, and treat these results as tentative.
  - If the effect is still ambiguous, recommend a reverse holdout - randomly return the old algorithm to a small share of users for 2-4 weeks to get a clean A/B estimate.

checks:
  - Assumption check - control series show no break on the launch date; pre-period fit and holdout forecast accuracy (MAPE, coverage of prediction intervals).
  - Placebo - fake intervention dates in the pre-period should show no significant effect.
  - Robustness - sensitivity to the trend prior, seasonal components, covariate set and pre-period length.
  - Uncertainty - report posterior intervals for cumulative and average effects and how they widen with the horizon.

sources:
  - https://arxiv.org/abs/1506.00356
  - https://google.github.io/CausalImpact/CausalImpact.html
  - https://doi.org/10.1093/ije/dyw098
```

<!-- METHOD_END -->

<!-- METHOD_START -->

## Fuzzy regression discontinuity design

```yaml
name: Fuzzy regression discontinuity design (RDD)

description: >
  Uses an assignment rule with a cutoff on a continuous running variable to compare units
  just below and just above the cutoff, which are similar in everything except the
  treatment. In Yandex Practicum students who score below 60 on the diagnostic test are
  offered extra mentoring, but compliance is imperfect on both sides (some students below
  60 do not use the support, some above 60 get it at a curator's request), so the design
  is fuzzy. The jump in the outcome at the cutoff gives the effect of the offer
  (intention to treat), and the ratio of the outcome jump to the jump in actual support
  use gives the effect of receiving support for compliers at the threshold (LATE).

goal: >
  Estimate the causal effect of the offer (ITT) and of actual use (LATE) of extra support
  on course completion and retention for students near the 60-point threshold, and
  translate it into cost-effectiveness (extra completions per mentor hour) to decide
  whether to expand or change the programme.

use_when:
  - Treatment is assigned or strongly influenced by a known cutoff on a continuous running variable (diagnostic score).
  - The probability of treatment jumps at the cutoff (strong first stage), even if compliance is imperfect.
  - There are enough observations close to the cutoff (several course cohorts pooled if needed).

do_not_use_when:
  - Key assumption violated - continuity; all other determinants of completion change smoothly at 60 and students or graders cannot precisely manipulate scores around the cutoff (retakes, rounding up), otherwise there is bunching and the comparison is biased.
  - Exclusion and monotonicity fail - crossing 60 changes something else (another programme uses the same cutoff), or some students get support only because they are above the threshold.
  - The decision concerns students far from the cutoff - the estimate is local to compliers near 60 and does not generalize to students with 30 points or curator-assigned students above the threshold.
  - The first stage is weak or the sample near the cutoff is small, which gives very wide confidence intervals; a discrete score with few values needs special methods.

required_data:
  - Unit of observation - student (with course and cohort).
  - Period - several course cohorts for sample size, outcome window until course end plus the retention horizon (for example 3 months).
  - Fields - diagnostic_score (exact, with test version, date and retakes), cutoff value, support_offered, support_used (number of consultations), reason for assignment (threshold rule vs curator exception).
  - Outcomes - course_completed, retention (active in week k, continued to the next module or paid the next period).
  - Baseline covariates - demographics, prior education, course, cohort, payment type, used for balance checks.

procedure:
  - Center the running variable X = score - 60 and define offer and use indicators (use = at least one consultation).
  - Plot binned means of completion, offer and use against the score (rdplot) to see the discontinuities.
  - Estimate the first stage - the jump in P(support used) at the cutoff with local linear regression, triangular kernel and MSE-optimal bandwidth.
  - Estimate the reduced form (ITT) - the jump in completion and retention at the cutoff.
  - Estimate the fuzzy RD LATE as the reduced-form jump divided by the first-stage jump (local 2SLS) with robust bias-corrected confidence intervals (rdrobust).
  - Translate into cost-effectiveness - extra completions per 100 offers and per mentor hour - and compare with the cost of more mentors.
  - If the decision concerns students far from the cutoff, plan a new randomized experiment (tie-breaker design).

checks:
  - Assumption check - manipulation test of the score density at the cutoff (rddensity / McCrary) and covariate balance (no jumps in baseline covariates).
  - Placebo - fake cutoffs (50, 55, 65, 70) should show no jumps.
  - Robustness - bandwidth sensitivity (half and double the optimal), polynomial order, donut RD excluding scores right at the cutoff.
  - Uncertainty - robust bias-corrected confidence intervals and the first-stage F-statistic.

sources:
  - https://arxiv.org/abs/1911.09511
  - https://rdpackages.github.io/
```

<!-- METHOD_END -->

<!-- METHOD_START -->

## Tie-breaker experiment (randomization in a band around the threshold)

```yaml
name: Tie-breaker design (randomized experiment in a band around the threshold)

description: >
  Prospective experiment that combines rule-based assignment with randomization. Units
  far below the threshold always receive the treatment, units far above never do, and
  inside a band around the cutoff (for example 50-70 diagnostic points in Yandex
  Practicum) the offer of extra mentoring is randomized. The design gives an unbiased
  effect for the whole band rather than a single point, has much more statistical power
  than an RDD on the same sample, and with randomized offer and imperfect take-up it
  works as an encouragement design where the offer is an instrument for actual use.

goal: >
  Estimate the causal effect of offering (ITT) and using (LATE) extra support on course
  completion and retention across the range of scores where the policy decision is made
  (for example raising the threshold to 70), estimate how the effect changes with the
  score, and compute cost-effectiveness to decide how many mentors to add.

use_when:
  - The assignment rule can be changed for new cohorts and randomizing inside the band is ethically acceptable because the benefit there is uncertain.
  - The decision concerns students near or above the current threshold (expansion or moving the cutoff), where historical RDD is not informative.
  - Mentor capacity is limited, so randomization is a fair allocation rule.

do_not_use_when:
  - Key assumption violated - randomization inside the band is respected and there is no interference; if curators override assignments, mentors shift capacity between arms, or students share materials, the comparison is biased (overrides must be logged and analysed as ITT).
  - Withholding support from students for whom it is known to help is unacceptable (keep everyone below the band treated).
  - The decision is needed now - completion is observed months later, so use RDD on historical data in the meantime.
  - Cohorts are too small to reach the required power even within the band.

required_data:
  - Unit of randomization - student, stratified by score bucket and cohort.
  - Period - one or more new course cohorts with follow-up until course end plus the retention horizon.
  - Fields - diagnostic_score, in_band flag, random assignment, support_used (consultations), curator overrides.
  - Outcomes - course completion, retention, satisfaction; cost - mentor hours per student.
  - Pre-treatment covariates for stratification and regression adjustment (prior education, cohort, activity in the first week).

procedure:
  - Pre-register band width, assignment probability inside the band (for example 50%), primary metric (completion), secondary metrics (retention), MDE and analysis plan.
  - Estimate power using the expected take-up rate, because non-compliance dilutes the ITT effect.
  - Assign - below the band always offer, above the band never offer, inside the band stratified randomization by score bucket and cohort.
  - Log all exceptions, including support given to control students at a curator's request.
  - Estimate ITT inside the band as the difference in completion with regression adjustment on score and covariates; estimate LATE with 2SLS using the random offer as an instrument for use; estimate heterogeneity with a treatment x score interaction.
  - Compute cost-effectiveness and choose the threshold and mentor capacity.

checks:
  - Assumption check - balance of covariates and sample ratio inside the band, take-up by arm and contamination rate (control students receiving support).
  - Data quality - differential attrition between arms in outcome measurement.
  - Robustness - ITT vs LATE vs per-protocol, with and without covariates, pre-registered heterogeneity only.
  - Uncertainty - confidence intervals with correction for multiple outcomes.

sources:
  - https://arxiv.org/abs/1808.07563
  - https://arxiv.org/abs/1911.09511
```

<!-- METHOD_END -->
