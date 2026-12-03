# Dust Mite Sensitization in America

Analyzing CDC NHANES 2005-2006 allergen-specific IgE data in Python/pandas.

## The questions

1. What share of Americans are sensitized to dust mites?
2. Does sensitization vary by age, sex, or race/ethnicity?
3. How does total IgE track with specific sensitization?

## Data

CDC NHANES 2005-2006 allergy component, public and de-identified. Files: AL_IGE_D.XPT, AGQ_D.XPT, MCQ_D.XPT, DEMO_D.XPT, downloaded directly from CDC and merged on SEQN. IgE file rows: n = 9,440. Analytic sample (both mite IgEs measured and AGQ100 answered): n = 8,257.

Sensitized means either Der p 1 (LBXID1) or Der f 1 (LBXID2) at or above 0.35 kU/L, the clinical cutoff. Variables: LBXID1 (D. pteronyssinus), LBXID2 (D. farinae), LBXIGE (total IgE), RIDAGEYR, RIAGENDR (1 = male, 2 = female), RIDRETH1 (1 = Mexican American, 2 = Other Hispanic, 3 = Non-Hispanic White, 4 = Non-Hispanic Black, 5 = Other Race - Including Multi-Racial, per the CDC DEMO_D codebook).

Sources: CDC NHANES 2005-2006 (data and documentation): https://wwwn.cdc.gov/nchs/nhanes/continuousnhanes/default.aspx?BeginYear=2005
Comparison prevalence: Salo et al., Journal of Allergy and Clinical Immunology, 2014.

## Method

Merged the four files on SEQN, kept the 8,257 people with both mite IgEs measured and AGQ100 answered, and flagged sensitized as either mite IgE at or above 0.35 kU/L. Age bands use ages 6 and older (n = 7,398), matching the weighted prevalence framing: 6-12, 13-19, 20-39, 40-59, 60+. Children under 6 (n = 859, 11.1 percent sensitized) are reported separately, not folded into the 6-12 band. All percentages below are unweighted sample percentages, not survey-weighted national estimates.

## Findings

1. Dust mite sensitization: weighted estimate 20.4 percent in ages 6 and older (either Der p 1 or Der f 1 at or above 0.35 kU/L), matching Salo 2014 at 20.3 percent. Unweighted in the analytic sample (n = 8,257): 22.0 percent.
2. Sensitization varies by age, sex, and race/ethnicity (unweighted, analytic sample n = 8,257; age bands restricted to age 6+, n = 7,398). By age: 6-12, 22.1 percent (n = 1,175); 13-19, 29.3 percent (n = 1,730); 20-39, 28.3 percent (n = 1,701); 40-59, 18.3 percent (n = 1,380); 60+, 15.7 percent (n = 1,412). It peaks in teens and young adults and is lowest in young children and older adults. By sex: male 24.6 percent (n = 4,021); female 19.6 percent (n = 4,236). By race/ethnicity: Mexican American 21.8 percent (n = 2,202); Other Hispanic 24.7 percent (n = 271, small group, read with caution); Non-Hispanic White 17.0 percent (n = 3,269); Non-Hispanic Black 29.2 percent (n = 2,136); Other Race - Including Multi-Racial 24.3 percent (n = 379).
3. Total IgE tracks with sensitization and symptoms: median total IgE was 253 kU/L in the sensitized plus symptomatic group, 167 in sensitized only, 43 in symptomatic only, and 34 in neither.

## Caveats

1. Unweighted group counts and percentages describe the sample only; any poster or paper must use the survey weights (WTMEC2YR), strata (SDMVSTRA), and PSUs (SDMVPSU).
2. Values of exactly 0.25 kU/L are the CDC below-detection fill value, not real measurements.
3. NHANES 2005-2006 is a cross-sectional snapshot. It shows association, not cause.
4. Do not quote current asthma or rhinitis rates by group: asthma is part of the symptomatic definition, so those rates are definitional, not findings.

## How to run

Upload `nhanes_dust_mite_sensitization.ipynb` to Google Colab and run the cells top to bottom. The notebook downloads the CDC files itself. The Q2 demographics run used the same merge and sensitized flag, with age bands restricted to ages 6 and older.
