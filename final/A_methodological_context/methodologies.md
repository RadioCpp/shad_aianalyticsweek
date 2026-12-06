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

## Generalized synthetic control for staggered regional rollouts

```yaml
name: Generalized synthetic control (interactive fixed effects) for staggered rollouts in several regions

description: >
  Quasi-experimental method built for exactly this setting - several units were treated
  without randomization, at different dates, and treated and untreated units follow
  different trends and seasonal patterns. It fits on untreated regions (and on treated
  regions before their launch) a factor model - region and week fixed effects plus a few
  latent time factors with region-specific loadings - and imputes for every treated
  region and every post-launch week the counterfactual outcome without the change. The
  effect is actual minus imputed, so each region gets its own effect path by week since
  launch, and staggered dates need no special aggregation. Unlike difference-in-differences
  it does not require parallel trends, and unlike classic synthetic control it handles
  many treated units with different launch dates in one model. Close relatives are matrix
  completion and synthetic difference-in-differences. Typical case is Yandex Market, where
  the delivery price was raised in seven purposefully selected regions with high last-mile
  cost at different dates; delivery revenue grew while orders fell in part of the regions.

goal: >
  Estimate the causal effect of the delivery price increase on orders, GMV, revenue and
  margin (absolute margin and margin rate) in the treated regions, overall, region by
  region and week by week since launch; explain through which channels it works -
  conversion to order, basket size, purchase frequency, active buyers and the shift to
  pickup points; answer whether the extra delivery revenue compensates the lost orders and
  logistics costs; decide whether the new price should be kept, stopped or expanded; and
  state what can and cannot be concluded about other regions and about the long term.

use_when:
  - A change was applied without randomization to several purposefully selected regions that differ from the others, many regions stayed untreated, and a retroactive A/B test is impossible.
  - Launch dates differ between the treated regions (staggered adoption), and weekly metrics are available before and after each launch for treated and untreated regions.
  - Regions have different trends and seasonality, so the parallel-trends assumption of difference-in-differences is not credible, but these differences can be described by a few common time factors with region-specific loadings learned from the untreated regions.
  - The decision (keep, stop or expand) needs a causal estimate with uncertainty for revenue, orders and margin, region by region and week by week.

do_not_use_when:
  - Key assumption violated - the outcome without the change follows the factor model (fixed effects plus a few common factors) and the timing of the change does not depend on unobserved shocks of the treated region; if the model does not reproduce the treated regions before launch, or a region-specific shock (local competitor action, logistics failure, marketing campaign) hits only treated or only control regions after launch, the estimate is biased.
  - Too short a pre-period (fewer weeks than needed to estimate the factor loadings of each treated region) or a treated region whose pattern is not spanned by the factors of untreated regions - the imputation extrapolates; report that region separately and do not draw a causal conclusion for it.
  - Spillovers into control regions - buyers of treated regions start ordering through neighbouring control regions, or logistics capacity moves between regions, so the controls are affected by the change. (A shift of buyers to pickup points inside a treated region is not a violation - it is part of the effect and is measured as an outcome.)
  - Anticipation - the price increase was announced in advance and demand shifted before the launch week.
  - The goal is to transfer the result to regions unlike the treated ones (cheap last mile, big cities, other competition) or to the long term beyond the observed weeks - the method gives the effect on the treated regions over the observed period only; transfer needs a heterogeneity analysis and a randomized geo test, long-term effects need continued monitoring or a holdback.

required_data:
  - Unit of observation - region x week; unit of treatment - region.
  - Period - at least one year of weekly history before the first launch (to cover annual seasonality and estimate the factor loadings; if less is available, flag seasonality as weakly identified) and at least 8-12 weeks after each region's launch, so that slow effects on purchase frequency become visible.
  - Fields - region_id, week, treated flag, launch week per region, delivery price before and after the change (size of the increase per region) and share of orders that pay for delivery.
  - Outcomes - orders, GMV, delivery revenue and total revenue, margin and margin rate, logistics cost per order.
  - Channel metrics - visitors or sessions and conversion to order, active buyers, purchase frequency (orders per active buyer), average basket size (GMV per order), share of orders delivered to pickup points, repeat purchase rate of buyers active before launch.
  - Region characteristics measured before launch - audience characteristics, assortment, logistics cost, delivery time, competitor presence; used to check the fit and to explain heterogeneity.
  - Calendar of other changes and campaigns by region, to exclude contaminated control regions and weeks.

procedure:
  - Build the region x week panel, mark the seven treated regions with their launch weeks, and keep all treated regions in the analysis - never select or drop regions by their post-launch outcome (for example only those where orders fell).
  - Put outcomes on a comparable scale (logs or values indexed to each region's pre-period) so that region size and multiplicative seasonality do not distort the factor model.
  - Define the control pool - untreated regions without their own changes in the analysis window, excluding neighbours of treated regions that may receive spillover demand.
  - Fit the interactive fixed effects model on untreated region-weeks and on pre-launch weeks of treated regions; choose the number of factors by cross-validation on held-out pre-launch weeks.
  - Impute the counterfactual for every treated region and post-launch week; the effect is actual minus imputed.
  - Estimate the effect for each outcome (orders, GMV, delivery revenue, total revenue, margin, margin rate), then aggregate into an average effect on the treated regions weighted by their pre-period orders, and report the effect of each region.
  - Estimate the dynamics - effects by week since launch over a horizon observed for all cohorts, to see whether the order loss is immediate, grows or fades, while the delivery revenue gain appears at once.
  - Decompose the effect on orders and GMV through the metric tree - orders = visitors x conversion to order = active buyers x purchase frequency, GMV = orders x average basket size - by estimating the effect on each component; distinguish lost demand (fewer buyers, lower conversion or frequency) from consolidation of orders into larger baskets and from a shift to pickup points, because they have different economics.
  - Use the size of the increase as a dose - effect on orders and GMV per 1% of delivery price (elasticity) - so that regions with different increases and other price levels can be compared.
  - Compute uncertainty by parametric or block bootstrap of the factor model and by in-space placebo (assign the treatment to untreated regions and re-estimate), for the pooled and per-region effects.
  - Translate the effects into economics - change in margin = change in delivery revenue + change in GMV x take rate - change in logistics cost (including cheaper pickup delivery); extra delivery revenue per lost order compared with the contribution margin of an order; break-even drop in orders; reconcile with the directly estimated margin effect.
  - State the conclusion - if imputed pre-launch effects are near zero, placebos show nothing and results agree with synthetic difference-in-differences and a staggered-robust difference-in-differences estimator (Callaway-Sant'Anna), report a causal effect for the treated regions over the observed weeks with its interval; otherwise report it as a hypothesis and name the failed check; a raw before/after change is never reported as the effect, and nothing is claimed about effects beyond the observed horizon.
  - Decide - keep the price in regions where the margin effect is clearly positive and orders, active buyers and repeat purchases stay within the agreed guardrails, roll it back where it is negative, keep measuring where the interval contains zero; keep a holdback or continued monitoring of buyer retention in regions that keep the price; expand only to similar regions and only through a randomized geo test, never by extrapolation.

checks:
  - Assumption check - the model reproduces treated regions in held-out pre-launch weeks (imputed effects before launch near zero), the number of factors is stable under cross-validation.
  - Placebo - in-time placebo with a fake launch date in the pre-period and in-space placebo on untreated regions; the true effect must stand out of the placebo distribution.
  - Data check - the delivery price actually changed only in treated regions from their launch weeks; no other campaigns or logistics changes in treated or control regions in the launch weeks; no growth of orders from treated-region buyers placed through control regions; metric definitions did not change.
  - Channel consistency - effects on conversion, active buyers, frequency and basket size multiply up to the effect on orders and GMV; the shift to pickup points is reported as part of the effect.
  - Robustness - agreement with synthetic difference-in-differences, synthetic control and staggered-robust difference-in-differences, different numbers of factors, leave-one-control-region-out and leave-one-treated-region-out, alternative pre-periods and post-launch horizons.
  - Uncertainty - placebo confidence intervals for every outcome, channel metric and the margin effect; with seven treated regions the minimum detectable effect is reported, and regions whose interval contains zero are reported as uncertain, not as winners or losers.

sources:
  - https://doi.org/10.1017/pan.2016.2
  - https://arxiv.org/abs/1710.10251
  - https://arxiv.org/abs/1812.09970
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
  popular albums were released.

goal: >
  Estimate the change in listening time, tracks played, retention and subscription
  conversion attributable to the new algorithm, net of trend, seasonality and other
  dated events, with credible intervals, and decide whether to keep the algorithm or
  roll back (or run a reverse holdout if the result is ambiguous).

use_when:
  - The intervention has a single sharp date and affects all users, and a long pre-period (18 months of daily data) with stable patterns is available.
  - There are control series that predict the outcome but are not affected by the intervention (listening from search and own library, surfaces without the new ranking, installs from channels not used by the campaign), and other events are known and dated.
  - The effect is expected to appear immediately or with a known ramp-up.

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
