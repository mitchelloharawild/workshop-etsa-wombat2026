# Workshop narrative

The content and ordering of the slides, as of 2026-11-29. The sources are
`slides/patterns/index.qmd` and `slides/seasons/index.qmd`; update this file
when sections are added or moved.

## Arc

**Represent time correctly → wrangle it → see patterns → separate them → scale to
many series → study seasonality in detail.**

| Session | Deck | Question | Exercises |
|---|---|---|---|
| 1 | Time series data and patterns (`patterns`) | What is time series data, and what patterns are in it, across many series? | 1–7 |
| Break | | | |
| 2 | Seasonality and calendrical patterns (`seasons`) | What shape is the seasonality, how is it changing, and how do several seasons combine? | 8–15 |

The workshop is on 30 November 2026, 1:30pm to 5:00pm: 3 hours of content and a
30 minute break.

## Session 1: time series data and patterns

### 0. Opening

1. Title
2. Today's goals and expectations
3. Recording notice
4. Who am I?
5. Who are you? Polls on R and time series experience

### 1. Tidy time series data

1. The packages, installing and loading them (**load mixtime last**)
2. Examples of time series, then a word cloud of the audience's own
3. All time series have an index and measurements; some have keys
4. The tsibble format, using `tourism`
5. **Ex 1**: identify the index, keys and measurements of `pedestrian`
6. `as_tsibble()`
7. **Ex 2**: convert `aus_accommodation`

### 2. Representing time (mixtime)

1. Why time is tricky
2. Time classes for each granularity
3. Arithmetic and durations
4. Linear and cyclical time
5. Extra: `time_components()` and `time_parse()` with `lin()` and `cyc()`
   (skippable; the notation returns in axis labels)
6. Mixing granularities: conversions must be certain
7. mixtime as a tsibble index; update the workshop datasets
8. Creating a tsibble: tidy, class the time, convert (follow along with `tourism`)
9. **Ex 3**: redo Ex 2 with the appropriate time class

### 3. Manipulating time series

1. tidyverse verbs apply. **Ex 4**: total visitors to Victoria
2. The index is always kept; `as_tibble()` and `index_by()` to change this
3. Temporal aggregation, keeping only complete years

### 4. Visualising time series

1. The patterns: trend, seasonality, cycles, covariates, events, anomalies
2. Time plots: `autoplot()`
3. Mixed granularities: `stat_summary_time()`
4. Lag plots
5. Morph: time plot → lag plots → ACF (beer)
6. ACF plots (scripts), then a poll matching series to their ACF
7. Seasonal or cyclical? Definitions, then polls on deaths (seasonal), lynx
   (cyclical), bricks (both) and Amazon (neither), each with its ACF
8. **Ex 5**: describe the patterns of Victorian tourism

### 5. Decomposition

1. STL: $y_t = S_t + T_t + R_t$
2. Additive and multiplicative patterns, then a poll on retail turnover
3. `log()` makes multiplicative patterns additive
4. `STL()`, `components()` and `autoplot()`
5. Slider: trend and seasonal windows
6. Seasonal adjustment
7. **Ex 6**: decompose antidiabetic script costs, then the answer

### 6. Many series (features)

1. `tourism` has 304 series, too many for one time plot
2. `features()` with `feat_stl`: trend and seasonal strength
3. Plot the features, then a poll on the most seasonal purpose
4. **Ex 7**: plot the most seasonal series, then the answer and the most trended
5. Peak seasons (cyclical time) by state: table, choropleth, heatmap of
   seasonal effects, then choropleths by purpose
6. Other features and their applications

### Close

Break slide, previewing seasonal patterns, multiple seasonality and holiday
effects.

## Session 2: seasonality and calendrical patterns

Each plot is motivated by a limitation of the one before it.

### 0. Recap

1. Title, and setup code to catch up after restarting R
2. The time plot with `autoplot()`, then with `geom_time_line()`
3. Time scales: `scale_x_mixtime()`
4. Question: how can we see the **shape** of seasonality?

### 1. Season plots (looping time)

1. **Ex 8**: `coord_loop()`, then the answer
2. Morph: how looping works (after Ex 8, as its last step is the answer)
3. Why loop time, rather than use seasonal factors? (follows the morph's
   December to January connection)
4. **Ex 9**: describe the shape; poll on the trough month
5. Circular time: `coord_radial()`
6. The helper `gg_season()` and its `period`
7. Slider: what if the loop is the wrong length?

### 2. Changing seasonality (subseries plots)

A chain of "can we do better?" with Australian gas production:

1. **Ex 10**: peak and trough quarters; poll
2. Season plot → log scale (stabilise the variation) → STL seasonal component
   (remove the trend) → linear time coloured by quarter
3. Morph: time plot → subseries plot
4. Facet by quarter, then the helper `gg_subseries()`, best used with STL
5. **Ex 11**: is the seasonality of scripts changing? Poll, then the answer
6. Recap: time, season and subseries plots

### 3. Complex seasonality

Introduced with Victorian electricity demand (four animations), then three
strategies, presented in this order. Aggregation hides some seasons, MSTL
models them, and where the model fails (interactions, holidays) calendar plots
show each day directly.

#### 3a. Temporal aggregation

1. Annual, weekly and daily patterns are hidden at 30 minutes
2. Weekly totals, keeping only complete weeks
3. `stat_summary_time()`, recalling annual gas production in session 1
4. Season plot over ISO years
5. Pedestrians: annual, then **Ex 12** on the weekly pattern and its answer

#### 3b. Time zones

Before looking at daily patterns:

1. Daylight saving: repeated hours, and days that aren't 24 hours
2. Absolute and local time on a plot

#### 3c. Seasonal decomposition (MSTL)

1. Decompose annual, weekly and daily seasonality
2. Season plot of each, then combined; the model is additive
3. **Ex 13**: decompose pedestrian counts
4. The model fails when seasonalities interact
5. Combine them, and separate weekdays from weekends

#### 3d. Calendar plots

1. When seasonalities interact or days differ, look at each day directly
2. `coord_calendar()` with electricity demand and holidays
3. **Ex 14**: calendar plot of pedestrians, then the answer

### 4. Synthesis

1. **Ex 15**: find an interesting series with features and explain its
   seasonality (links back to session 1), then an example answer
2. Which tool for which question?

| Question | Tool |
|---|---|
| Which series are interesting? | Features |
| What patterns are there? | Time plot |
| Is it trend or seasonality? | STL decomposition |
| What shape is the seasonality? | Season plot (`coord_loop()`) |
| Is the seasonality changing? | Seasonal subseries plot |
| Are holidays different? | Calendar plot |

The rows follow an analysis from start to finish, as in Ex 15.

### Close

Further reading (fpp3), feedback form and links.

## Recurring threads

* **Datasets** return with more depth: `tourism` (tsibbles → features → Ex 15),
  scripts (time plot → ACF → season and subseries plots), gas (aggregation → lag
  plots → season and subseries plots), `vic_elec` and `pedestrian` (complex
  seasonality).
* **Linear and cyclical time** is introduced with mixtime, then used for peak
  seasons, axis labels and looping.
* **STL** is introduced in session 1, reused to isolate seasonality, and extended
  to multiple seasonalities.
* **Demonstrate, then practise**: demonstrations use one dataset, and exercises
  often apply the idea to another. `exercises.qmd` has all 15 with answers.
