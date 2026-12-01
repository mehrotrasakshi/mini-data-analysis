# Mini Data-Analysis: Deliverable 2


Total points available: 61

# Task 0: Setup

Begin by loading your data and the tidyverse package below:

**0.1: Load Packages**

Typically, R Packages are loaded in at the very beginning of the
analysis. If you later want to use other packages, please come back and
add them here:

``` r
library(tidyverse)
library(moderndive)
library(here)

# Load and tidy Rolling Stone data from Deliverable 1
rs_raw <- read_csv(here::here("RollingStone500.csv"), show_col_types = FALSE)

tidy_rs <- rs_raw |>
  janitor::clean_names() |>
  select(clean_name, album, release_year, artist_gender, spotify_popularity) |>
  mutate(
    spotify_popularity = as.numeric(na_if(spotify_popularity, "Not on Spotify")),
    artist_gender = as.factor(artist_gender),
    decade = floor(release_year / 10) * 10
  ) |>
  drop_na(release_year, spotify_popularity, artist_gender)

head(tidy_rs)
```

    # A tibble: 6 × 6
      clean_name     album      release_year artist_gender spotify_popularity decade
      <chr>          <chr>             <dbl> <fct>                      <dbl>  <dbl>
    1 Frank Sinatra  In the We…         1955 Male                          48   1950
    2 Bo Diddley     Bo Diddle…         1955 Male                          50   1950
    3 Elvis Presley  Elvis Pre…         1956 Male                          58   1950
    4 Frank Sinatra  Songs for…         1956 Male                          62   1950
    5 Little Richard Here's Li…         1957 Male                          64   1950
    6 Beyonce        Lemonade           2016 Female                        73   2010

# Task 1: Your Research Questions

### 1.1: Write Research Questions (1 point)

First, write out the two research questions you defined in Milestone 1.
If you’d like to refine them, you can do so here and just write the new
question. This will guide your work through Milestone 2:

<!-------------------------- Start your work below ---------------------------->

Q1 (Primary): Is there a relationship between an album’s release year
and its Spotify popularity?

Q2 (Secondary): Does the relationship between release year and Spotify
popularity differ by artist gender?

<!----------------------------------------------------------------------------->

# Task 2: Summarizing Your Data

### 2.1: Summarize Over Levels of a Categorical Variable **(8 points)**

Use your `tidyverse` knowledge to create one table that calculates mean
of one numeric variable for each of the levels of another categorical
variable (for example, the mean age of each class in the titanic data).

Show the outputted table.

<!-------------------------- Start your work below ---------------------------->

``` r
mean_pop_by_gender <- tidy_rs |>
  group_by(artist_gender) |>
  summarise(
    mean_spotify_popularity = mean(spotify_popularity, na.rm = TRUE),
    .groups = "drop"
  )

mean_pop_by_gender
```

    # A tibble: 4 × 2
      artist_gender mean_spotify_popularity
      <fct>                           <dbl>
    1 Female                           58.1
    2 Male                             55.8
    3 Male/Female                      53.3
    4 N/A                              25  

<!----------------------------------------------------------------------------->

### 2.2: Plot Distributions (8 points)

- **2.2.1** Use `ggplot` to plot the distribution of one of the numeric
  variables in your tidied data set.

- **2.2.2** Use `ggplot` to create a visualization showing the relative
  proportions of each category/level for one of categorical variable in
  your tidied data set.

Clearly label the variable that is being plotted in each plot. Make sure
the output is as clear as possible, provide an English title along with
readable x and y column names

<!-------------------------- Start your work below ---------------------------->

``` r
# 2.2.1: Distribution of a numeric variable (spotify_popularity)
ggplot(tidy_rs, aes(x = spotify_popularity)) +
  geom_histogram(binwidth = 5, fill = "steelblue", color = "white") +
  labs(
    title = "Distribution of Spotify Popularity Across Ranked Albums",
    x = "Spotify Popularity Score",
    y = "Number of Albums"
  )
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-3-1.png)

``` r
# 2.2.2: Relative proportions of a categorical variable (artist_gender)
ggplot(tidy_rs, aes(x = artist_gender, y = after_stat(prop), group = 1)) +
  geom_bar(fill = "darkseagreen") +
  labs(
    title = "Proportion of Albums by Artist Gender",
    x = "Artist Gender",
    y = "Proportion of Albums"
  )
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-3-2.png)

<!----------------------------------------------------------------------------->

# Task 3: Exploring Relationships

### 3.1: Visualize Relationships **(12 points)**

Now, for *each* of your research questions, choose one Graphing Task.
Discuss the results (does this help answer your research question, or
point toward more things to further explore?).

Ensure that the output of each operation is printed!

Also make sure that you’re using `dplyr` and `ggplot2` rather than base
R. Outside of this project, you may find that you prefer using base R
functions for certain tasks, and that’s just fine! But part of this
project is for you to practice the tools we learned in class, which is
dplyr and ggplot2.

**Graphing Tasks:**

- G1. Create a graph of your choosing, make one of the axes logarithmic,
  and format the axes labels so that they are easier to read but still
  say what is being measured (log-scaled).

- G2. Make a graph where it makes sense to customize the alpha
  transparency.

- G3. Create a graph that has at least two geom\_\* layers.

- G4. Create 3 histograms, with each histogram having different sized
  bins. Pick the “best” one and explain why it is the best.

- G5: Create a graph where you map the colour of a line/point/plot to
  the level of categorical variable, using a colourblind-friendly
  palette

- G6: Create a plot that involves facets (sub-panels)

All of your plots should follow the guidelines presented in class with
clear axis labels, titles, etc.

<!------------------------- Start your work below ----------------------------->

**Primary Question:**

Task:

``` r
# Plot 1
plot_primary <- tidy_rs |>
  ggplot(aes(x = release_year, y = spotify_popularity)) +
  geom_point(alpha = 0.4, color = "navy") +
  labs(
    title = "Spotify Popularity vs. Release Year",
    x = "Release Year",
    y = "Spotify Popularity Score"
  )

plot_primary
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-4-1.png)

Discussion: Setting alpha = 0.4 helps reduce overplotting where multiple
albums share similar release years and popularity scores. Visually,
newer albums tend to have somewhat higher popularity scores on average,
though there is wide spread across all decades, so release year alone
only partially explains popularity.

**Secondary Question:**

Task:

``` r
# Plot 2
plot_secondary <- tidy_rs |>
  ggplot(aes(x = release_year, y = spotify_popularity, color = artist_gender)) +
  geom_point(alpha = 0.5) +
  geom_smooth(method = "lm", se = FALSE) +
  scale_color_brewer(palette = "Dark2") +
  labs(
    title = "Spotify Popularity Over Time by Artist Gender",
    x = "Release Year",
    y = "Spotify Popularity Score",
    color = "Artist Gender"
  )

plot_secondary
```

    `geom_smooth()` using formula = 'y ~ x'

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-5-1.png)

Discussion: Using scale_color_brewer(palette = “Dark2”) gives a
colorblind-friendly palette across Female, Male, and Male/Female
artists. All three groups show a positive upward trend over time, with
Male and Female trend lines fairly close and Male/Female having fewer
data points (n = 64). This points toward testing an interaction model in
Task 3.2 to see if the slopes truly differ.

<!----------------------------------------------------------------------------->

### 3.2: Fit a Model **(3 points)**

Fit a linear model or run a hypothesis test that provides insight on
this variable with respect to the research question. Store the model
object as a variable, and print its output to screen.

<!-------------------------- Start your work below ---------------------------->

``` r
pop_lm <- lm(spotify_popularity ~ release_year * artist_gender, data = tidy_rs)

summary(pop_lm)
```

    Call:
    lm(formula = spotify_popularity ~ release_year * artist_gender, 
        data = tidy_rs)

    Residuals:
        Min      1Q  Median      3Q     Max 
    -40.025 -10.379   0.833  10.761  28.149 

    Coefficients: (1 not defined because of singularities)
                                            Estimate Std. Error t value Pr(>|t|)
    (Intercept)                           -546.23089  182.01014  -3.001  0.00279
    release_year                             0.30326    0.09133   3.320  0.00095
    artist_genderMale                     -216.23000  202.19025  -1.069  0.28527
    artist_genderMale/Female               217.82938  349.33950   0.624  0.53315
    artist_genderN/A                       -30.74327   13.99043  -2.197  0.02834
    release_year:artist_genderMale           0.10980    0.10158   1.081  0.28013
    release_year:artist_genderMale/Female   -0.11086    0.17588  -0.630  0.52873
    release_year:artist_genderN/A                 NA         NA      NA       NA
                                             
    (Intercept)                           ** 
    release_year                          ***
    artist_genderMale                        
    artist_genderMale/Female                 
    artist_genderN/A                      *  
    release_year:artist_genderMale           
    release_year:artist_genderMale/Female    
    release_year:artist_genderN/A            
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    Residual standard error: 13.9 on 647 degrees of freedom
    Multiple R-squared:  0.1436,    Adjusted R-squared:  0.1357 
    F-statistic: 18.09 on 6 and 647 DF,  p-value: < 2.2e-16

<!----------------------------------------------------------------------------->

### 3.3: Investigate Your Model (3 points)

Produce something relevant from your fitted model: either predictions on
Y, or a single value like a regression coefficient or a p-value.

- Be sure to indicate in writing what you chose to produce.
- Your code should either output a tibble (in which case you should
  indicate the column that contains the thing you’re looking for), or
  the thing you’re looking for itself.
- Obtain your results using the `moderndive` package we have used in
  class.

<!-------------------------- Start your work below ---------------------------->

``` r
regression_table <- get_regression_table(pop_lm)
regression_table
```

    # A tibble: 8 × 7
      term                    estimate std_error statistic p_value lower_ci upper_ci
      <chr>                      <dbl>     <dbl>     <dbl>   <dbl>    <dbl>    <dbl>
    1 intercept               -546.      182.       -3.00    0.003 -904.    -189.   
    2 release_year               0.303     0.091     3.32    0.001    0.124    0.483
    3 artist_gender-Male      -216.      202.       -1.07    0.285 -613.     181.   
    4 artist_gender-Male/Fem…  218.      349.        0.624   0.533 -468.     904.   
    5 artist_gender-N/A        -30.7      14.0      -2.20    0.028  -58.2     -3.27 
    6 release_year:artist_ge…    0.11      0.102     1.08    0.28    -0.09     0.309
    7 release_year:artist_ge…   -0.111     0.176    -0.63    0.529   -0.456    0.235
    8 release_year:artist_ge…   NA        NA        NA      NA       NA       NA    

What I chose to produce: The regression table
(get_regression_table(pop_lm)), specifically looking at the estimate and
p_value columns.

Key values from the data:

The baseline slope for release_year (Female reference group) is about
0.303 (p ≈ 0.001), meaning each additional year is associated with
roughly a 0.30-point increase in Spotify popularity for Female artists.

The interaction terms release_year:artist_genderMale (estimate ≈ 0.110,
p ≈ 0.280) and release_year:artist_genderMale/Female (estimate ≈ -0.111,
p ≈ 0.529) are not statistically significant at the 0.05 level,
suggesting insufficient evidence that the slope differs strongly by
artist gender.

<!----------------------------------------------------------------------------->

# Task 4: Reading and writing data

Get set up for this exercise by making a folder called `output` in the
top level of your project folder / repository. You’ll be saving things
there.

### 4.1 Output Using `here()` (3 points)

Take a summary table that you made from Task 2.1, and write it as a csv
file in your `output` folder. Use the `here::here()` function.

- **Robustness criteria**: You should be able to move your Mini Project
  repository / project folder to some other location on your computer,
  or move this very `.qmd` file to another location within your project
  repository / folder, and your code should still work.
- **Reproducibility criteria**: You should be able to delete the csv
  file, and remake it simply by rendering this `.qmd` file.

<!-------------------------- Start your work below ---------------------------->

``` r
dir.create(here::here("output"), showWarnings = FALSE)

write_csv(
  mean_pop_by_gender,
  here::here("output", "mean_popularity_by_gender.csv")
)
```

<!----------------------------------------------------------------------------->

### 4.2 Input Using `here()` (3 points)

Write your model object from Task 3.2 to an R binary file (an RDS), and
load it again. Be sure to save the binary file in your `output` folder.
Use the functions `saveRDS()` and `readRDS()`.

- The same robustness and reproducibility criteria as in 4.1 apply here.

<!-------------------------- Start your work below ---------------------------->

``` r
saveRDS(pop_lm, here::here("output", "spotify_popularity_lm.rds"))

reloaded_lm <- readRDS(here::here("output", "spotify_popularity_lm.rds"))
reloaded_lm
```

    Call:
    lm(formula = spotify_popularity ~ release_year * artist_gender, 
        data = tidy_rs)

    Coefficients:
                              (Intercept)                           release_year  
                                -546.2309                                 0.3033  
                        artist_genderMale               artist_genderMale/Female  
                                -216.2300                               217.8294  
                         artist_genderN/A         release_year:artist_genderMale  
                                 -30.7433                                 0.1098  
    release_year:artist_genderMale/Female          release_year:artist_genderN/A  
                                  -0.1109                                     NA  

<!----------------------------------------------------------------------------->

# Task 5: Tidy Your Submission Overall

Check over your document and GitHub repository for the following:

### 5.1: Coherence **(2 points)**

The document should read sensibly from top to bottom, with no major
continuity errors. An example of a major continuity error is having a
data set listed for Task 3 that is not part of one of the data sets
listed in Task 1.

### 5.2: Error-free code **(2 points)**

For full marks, all code in the document should run without error and be
completely reproducible.

### 5.3 README **(6 points)**

There should be a file named `README.md` at the top level of your
repository. Its contents should automatically appear when you visit the
repository on GitHub.

Minimum contents of the README file:

- In a sentence or two, explains what this repository is, so that
  future-you or someone else stumbling on your repository can be
  oriented to the repository.
- List the files/folders contained in the repository
- In a sentence or two, briefly explains how to engage with the
  repository. You can assume the person reading knows the material from
  CSI 2300. Basically, if a visitor to your repository wants to explore
  your project, what should they know? How can they reproduce your
  report?

### 5.4 Generative AI Disclosure **(3 points)**

In this course, Generative AI can be used in the following ways:

- to clarify concepts discussed in class

- as an “advanced search engine” (i.e., searching error codes)

- debugging code that students wrote and attempted to debug on their own

Generative AI **CANNOT** be used to generate text or code (including
comments) from scratch.

Any use of Generative AI must be disclosed.

**To disclose your use, please copy and paste the following template
into the README of your GitHub Repository and fill out the relevant
details** \[in square brackets\]. BE SPECIFIC. Saying you used it to
debug your code is not enough. Explicitly describe where you got stuck

Here is an example of a specific, explicit debug:

> “I had the error `attempt to apply non-function` after running my
> code. I used Claude to help me identify that this error was due to me
> attempting to multiply two numbers together without the use of a `*`,
> i.e. `(2)(3)` instead of `2*3`.”

``` markdown

## Generative AI Statement 

Generative AI (through [LIST MODELS USED, i.e. ChatGPT, CoPilot)] was used to 
help me complete  this assignment in the following ways. 

1. [Describe here]

2. [Describe here]

...

I affirm that Generative AI was not used to generate text, code, or comments for 
my assessments. 
```

If you did not use Generative AI, please include the following in your
README:

``` markdown

## Generative AI Statement 

Generative AI was not used in any way throughout this assignment.
```

Assessments suspected of having AI-generated text and/or code, or
assignments where the Generative AI use was not disclosed, will be
flagged and temporarily assigned a grade of zero. Students will be
required to meet with the instructor to receive a grade.

### 5.5 Output **(4 points)**

All output on GitHub is readable, recent and relevant:

- All `.qmd` files have been rendered to their output `.md` files.
- All rendered `.md` files are viewable without errors on Github.
  Examples of errors: Missing plots, “Sorry about that, but we can’t
  show files that are this big right now” messages, error messages from
  broken R code
- All of these output files are up-to-date – that is, they haven’t
  fallen behind after the source (`.qmd`) files have been updated.
- There should be no relic output files. For example, if you were
  rendering a `.qmd` to `.html`, but then changed the output to be only
  a markdown file, then the `.html` file is a relic and should be
  deleted.

# Step 4: Submission

### 4.1: Tag a Release **(1 point)**

To submit this milestone, tag a release on GitHub and submit the link to
Canvas.
