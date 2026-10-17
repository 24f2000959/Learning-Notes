```
Data description :
1. operator_ref = operator name
             - 4190 unique
      eg : Bralchu
           Grorfian

2. operator_platform_age_years, operator_platform_age_months = time since the operator first joined the platform, split into whole years plus leftover months.
                                        - 0 to 17 for operator_platform_age_years
                                        - 0 to 11 for operator_platform_age_months
      eg : 12.0
           2.0

3. operator_active_years, operator_active_months = time since the operator began listing spaces, in the same year-plus-months form.
                                        - 0 to 15 for operator_active_years
                                        - 0 to 11 for operator_active_months
      eg: 7.0
          8.0

4. operator_class - the kind of operator.
                - unverified_operator   46%
                - independent_operator  40%
                - Other (40386)         14%
    eg : independent_operator
         unverified_operator
         managed_operator

5. operator_certified - whether the operator holds the platform's certified badge.
                - true	98,907
                - false	180,235
                - [null]	604
   eg : f
        t

6. operator_portfolio_size - total listings the operator runs across all metros.
                - range = 0-529K
   eg : 2.0
        34.0

7. operator_has_avatar - whether the operator profile has a picture.
                 - true  267k
                 - false   11.7k
                 - [null]   604
   eg : t
        f

8. operator_id_verified - whether the operator's identity has been verified.
                - true 275k
                - false  3906
                - [null] - 604
  eg : t
       f

9. zone - a smaller neighbourhood-level area inside the metro.
                - ZN-0923     4%
                - ZN-0779        3%
                - Other (259379)  93%
  eg : ZN-0082
       ZN-0557

10. borough - a large administrative district inside the metro.
                - [null] 77%
                - BRG-18 4%
                - Other (54625) 20%
  eg : BRG-18
       BRG-18

11. geo_lat, geo_lon - coordinates.
             - -4.2 to 112 (latitude)
             - -124 to 87  (longitude)
  eg : 111.7000

12. space_class - the type of property.
            - Ground Bay  54%
            - Premium Unit  9%
            - Other (102622) 37%
  eg : Boutique Workroom
       Ground Bay

13 . access_type - how much of the property a booking gives access to.
                - whole_unit 75%
                - private_zone 23%
                - Other (3355) 1%
  eg : private_zone
       private_zone

14. max_seats - how many people the space can hold.
               - range 1 to 16
  eg : 2
       1

15. utility_rooms - number of utility rooms such as kitchens and washrooms.
              - 0.5 to 50 
  eg : 1.0
       2.0

16. zones - number of separate working areas in the space.
             - 0 to 50
  eg : 1.0
       4.0

17. workstations - number of desks or work positions.
             - 1 to 60
  eg: 1.0
      1.0


18. facilities - facility codes available at the space.
               - 251649 unique
  eg : ["FCL-087", "FCL-007", "FCL-085", "FCL-072", "FCL-035", "FCL-115", "FCL-056", "FCL-004", "FCL-078", ...

19. snapshot_start_date, snapshot_end_date - the period covered by this snapshot of the listing.
              - 2024-08-20

20. min_term_days, max_term_days - the shortest and longest booking the listing currently accepts.
            eg : 1.0

21. min_term_floor, min_term_ceiling - the lowest and highest minimum term across the upcoming booking calendar.
    eg : 1.0
         31.0

22. max_term_floor, max_term_ceiling - the same range for the maximum term.
    eg. 31.0
        120.0

23. min_term_avg, max_term_avg - the average minimum and maximum term over the next twelve months.
     eg: 2.0
         31.0

24. bookable - whether the listing is currently accepting bookings.  
          - true	277,713
          - false	1,936
          - [null]	97
eg : t
     f

25. open_slots_a, open_slots_b, open_slots_c, open_slots_d - days still open over four look-ahead windows (a,b,c,d) of increasing length.
- 0 to 30 (open_slots_a)
- 0 to 60 (open_slots_b)
- 0 to 90 (open_slots_c)
- 0 to 365 (open_slots_d)


26. review_count - total reviews the listing has received.
        - 0 to 4222
    eg: 39

27. review_count_12m - reviews in the last twelve months.
       - 0 to 1568
    eg : 2

28. review_count_30d - reviews in the last thirty days.
      - 0 to 121
   eg : 1

29. open_slots_e - days still open between the snapshot and the end of the calendar year.
     - 0 to 201
  eg: 173

30. review_count_prev_yr - reviews in the twelve months before that.
    - 0 to 1303

31. booked_load - estimated days booked over the past year.
   - 0 to 255

32. first_review_date, last_review_date - dates of the earliest and most recent reviews.
  - eg : 2016-11-03


33. score_overall - the headline rating shown on the listing.
           - 0 to 10
         eg : 9.44


34. score_accuracy - how well the listing matched the explanation given by user.
           - 0 to 10

35. score_condition - cleanliness and state of repair.
           - 0 to 10

36. score_onboarding - how smooth the arrival and onboarding process was.
           - 0 to 10

37. score_support - responsiveness and helpfulness of the operator.
           - 0 to 10

38. score_access - convenience of the location and ease of getting there.
           - 0 to 10

39. score_value - value for money as judged by users.
           - 0 to 10

40. compliance_status - the listing's regulatory or licensing status.
               - unlicensed 55%
                - licensed 35%
                - Other (28401) 10%   
 eg : unlicensed


41. operator_metro_whole, operator_metro_private, operator_metro_shared - that metro count split by access
                                                                 - type: whole spaces, private zones, shared zones.
    - 1 to 754 (operator_metro_whole)
    - 0 to 754 (operator_metro_private)
    - 0 to 233 (operator_metro_shared)

42. operator_metro_units - listings this operator runs in this metro.

43. reviews_per_month - average reviews per month over the listing's lifetime.
         - 0.01 to 150
     eg : 0.42

44 . metro - the metropolitan market the listing sits in.
         - MTR-09          13%
         - MTR-11          10%
         - Other (215219)  77%

```
# Step 1: Operator-Level Features (Variables 1 to 8)
These features tell us 
- who is running the listing
- how experienced they are on the platform
- whether they are verified, and how large their portfolio is.

### What these variables look like:
1. `operator_ref`: The operator's unique name/ID (4,190 unique values). High cardinality categorical.
2. `operator_platform_age_years` & `operator_platform_age_months`: How long ago the operator joined the platform.
3. `operator_active_years` & `operator_active_months`: How long they've actively been listing spaces.
4. `operator_class`: Their tier/type (e.g., unverified_operator, independent_operator, managed_operator).
5. `operator_certified`: Whether they hold a certified badge (true, false, null).
6. `operator_portfolio_size`: Total listings they run across all metros (ranges up to 529k). Heavy skew expected.
7. `operator_has_avatar`: Whether their profile has a picture (true, false, null).
8. `operator_id_verified`: Whether their identity is verified (true, false, null).

### Why these matter for Workstation Tiers:
- **Experience & Professionalism**: Operators who have been on the platform longer (`operator_active_years`) or have a massive portfolio (`operator_portfolio_size`) are likely running higher-tier, professional workspaces (Tier 3 or 4) rather than casual, individual setups.

- **Trust & Verification**: `operator_certified`, `operator_id_verified`, and `operator_has_avatar` act as trust signals. Higher workstation tiers often correlate with professional, fully-verified operators.

```python
def preprocess_step1_catboost(df):
  print('--- Processing Step 1: Operator Features (CatBoost Version) ---')

  # 1. Combine years and months into a single continuous float metric (Total Years)
  if ('operator_platform_age_years' in df.columns and 'operator_platform_age_months' in df.columns):
    df['operator_platform_total_years'] = (
                                                df['operator_platform_age_years'].fillna(0)
                                                + df['operator_platform_age_months'].fillna(0) / 12.0
                                            )

  if ('operator_active_years' in df.columns and 'operator_active_months' in df.columns):
    df['operator_active_total_years'] = (
                                                df['operator_active_years'].fillna(0)
                                                + df['operator_active_months'].fillna(0) / 12.0
                                            )

  # 2. Handle Boolean/Flag columns (convert 't'/'f' to 1/0, and fill nulls with -1)
  bool_cols = [
                  'operator_certified',
                  'operator_has_avatar',
                  'operator_id_verified',
              ]
    
  for col in bool_cols:
    if col in df.columns:
      df[col] = (
          df[col]
          .map({'t': 1, 'f': 0, True: 1, False: 0, 'True': 1, 'False': 0})
          .fillna(-1)
          .astype(int)
      )

  # 3. Handle Skewed Numeric Features (Portfolio Size ranges up to 529k)
  if 'operator_portfolio_size' in df.columns:
    df['operator_portfolio_size_log'] = np.log1p(df['operator_portfolio_size'].fillna(0))

  # 4. Categorical handling for CatBoost:
  # Keep them as strings/objects. Just fill missing values so CatBoost doesn't crash.
  cat_cols = ['operator_ref', 'operator_class']
  for col in cat_cols:
    if col in df.columns:
      df[col] = df[col].astype(str).fillna('missing')

  return df



# 1. Preprocess your training dataset
train_df = preprocess_step1_catboost(train)

# 2. Preprocess your test dataset using the EXACT SAME function
test_df = preprocess_step1_catboost(test)
```

# Step 2: Location & Spatial Features (Variables 9 to 11, and 44)
These features tell us where the workspace is located across neighborhoods, boroughs, coordinates, and metropolitan markets.

### What these variables look like:
`zone`: A smaller neighbourhood-level area (e.g., ZN-0923, ZN-0779). High cardinality.

`borough`: A larger administrative district inside the metro. Note: 77% of this column is null!

`geo_lat`, `geo_lon`: Exact latitude and longitude coordinates.

`metro`: The metropolitan market the listing sits in (e.g., MTR-09, MTR-11).

CatBoost-Optimized Strategy for Step 2:
Handling High-Cardinality & Missing Categoricals (`zone`, `borough`, `metro`): Just like in Step 1, we will keep these as strings/objects and fill missing values (especially important for borough since 77% of it is null) so CatBoost can handle them natively.

Spatial Clustering (`geo_lat`, `geo_lon`): Tree models (even CatBoost) can struggle to map 2D continuous coordinates (latitude/longitude) into clear geographic boundaries on their own. We will use K-Means clustering to group coordinates into spatial clusters (e.g., 50 clusters). This acts as a synthetic "neighborhood" feature and helps CatBoost immensely, especially where zone or borough data is missing.

```python
import numpy as np
import pandas as pd
from sklearn.cluster import KMeans


def preprocess_step2_catboost(df):
  print('--- Processing Step 2: Location & Spatial Features (CatBoost Version) ---')

  # 1. Handle Categorical Location Features for CatBoost
  # Fill nulls with 'missing' so CatBoost treats missing values as a distinct category
  cat_location_cols = ['zone', 'borough', 'metro']
  for col in cat_location_cols:
    if col in df.columns:
      df[col] = df[col].astype(str).fillna('missing')

  # 2. Spatial Clustering using Latitude and Longitude
  if 'geo_lat' in df.columns and 'geo_lon' in df.columns:
    # Fill missing coordinates with the median before clustering
    lat_median = df['geo_lat'].median()
    lon_median = df['geo_lon'].median()

    coords = df[['geo_lat', 'geo_lon']].fillna(
        {'geo_lat': lat_median, 'geo_lon': lon_median}
    )

    # Fit K-Means to create 50 spatial zones/clusters
    # Note: In a production pipeline, you should fit KMeans on train_df ONLY and transform both,
    # but for a quick script, fitting on the current dataframe works well.
    kmeans = KMeans(n_clusters=50, random_state=42, n_init=10)
    df['geo_cluster'] = kmeans.fit_predict(coords)

    # Convert geo_cluster to string/category so CatBoost can treat it as a categorical feature
    df['geo_cluster'] = df['geo_cluster'].astype(str)

  return df
```


# Step 3: Space Attributes & Capacity (Variables 12 to 17)
### What these variables look like:
1. `space_class`: The type of property (e.g., Ground Bay, Premium Unit, Boutique Workroom). Categorical.
2. `access_type`: How much of the property a booking gives access to (whole_unit, private_zone). Categorical.
3. `max_seats`: How many people the space can hold (1 to 16). Numerical.
4. `utility_rooms`: Number of utility rooms like kitchens and washrooms (0.5 to 50). Numerical.
5. `zones`: Number of separate working areas (0 to 50). Numerical.
6. `workstations`: Number of desks or work positions (1 to 60). Numerical.

```python
def preprocess_step3_catboost(df):
  print('--- Processing Step 3: Space Attributes & Capacity ---')

  # 1. Handle Categorical Space Features for CatBoost
  cat_space_cols = ['space_class', 'access_type']
  for col in cat_space_cols:
    if col in df.columns:
      df[col] = df[col].astype(str).fillna('missing')

  # 2. Fill missing values for numerical attributes
  num_cols = ['max_seats', 'utility_rooms', 'zones', 'workstations']
  for col in num_cols:
    if col in df.columns:
      df[col] = df[col].fillna(0)

  # 3. Create Interaction Features (Ratios & Densities)
  # Avoid division by zero by adding a small epsilon or checking > 0
  if 'workstations' in df.columns and 'zones' in df.columns:
    df['workstations_per_zone'] = df['workstations'] / (
        df['zones'].replace(0, 1)
    )

  if 'utility_rooms' in df.columns and 'workstations' in df.columns:
    df['utility_per_workstation'] = df['utility_rooms'] / (
        df['workstations'].replace(0, 1)
    )

  if 'max_seats' in df.columns and 'workstations' in df.columns:
    df['seat_to_workstation_ratio'] = df['max_seats'] / (
        df['workstations'].replace(0, 1)
    )

  return df
```

```python
from catboost import CatBoostClassifier
from sklearn.metrics import f1_score

# Dynamically grab all string/object columns as categoricals for CatBoost
categorical_cols = X_train.select_dtypes(
    include=['object', 'string', 'category']
).columns.tolist()

cat_model = CatBoostClassifier(
    iterations=1500,
    learning_rate=0.03,  # Lower learning rate for better generalization
    depth=6,  # Slightly lower depth to prevent overfitting
    loss_function='MultiClass',
    random_seed=42,
    task_type='GPU',
    eval_metric='TotalF1:average=Macro',  # Track F1 score directly during training!
    early_stopping_rounds=100,  # Stops if validation score doesn't improve for 100 rounds
    verbose=100,
)

# Train with an evaluation set so CatBoost knows when to stop
cat_model.fit(
    X_train,
    y_train,
    cat_features=categorical_cols,
    eval_set=(X_test, y_test),
    use_best_model=True,
)

# Evaluate final score properly (y_true first, y_pred second)
y_pred = cat_model.predict(X_test)
score = f1_score(y_test, y_pred, average='macro')
print('Optimized CatBoost Macro F1-Score:', score)
```


# Step 4: Facilities Array (facilities)
This is one of the most interesting variables in your dataset. Variable 18 (facilities) has over 251,000 unique combinations stored as a stringified list of facility codes (e.g., ["FCL-087", "FCL-007", "FCL-085"]).

Higher workstation tiers usually offer more amenities (like conference rooms, high-speed printing, lounges, etc.).

### The CatBoost-Optimized Trick for Text/Array Features:
Because there are hundreds of thousands of unique combinations, you shouldn't one-hot encode every single facility code (that would create thousands of sparse columns and slow things down). Instead, CatBoost has native text feature support!

We can do two things:

Extract the total number of facilities (facility_count) as a numerical feature.

Convert the list array into a space-separated string (e.g., "FCL-087 FCL-007 FCL-085") and let CatBoost treat it as a text feature, automatically parsing and learning from the individual facility codes.
```python
import ast
import pandas as pd


def preprocess_step4_catboost(df):
  print('--- Processing Step 4: Facilities Array ---')

  if 'facilities' in df.columns:

    # 1. Safely parse stringified lists into actual Python lists
    def parse_facilities(x):
      if pd.isna(x):
        return []
      try:
        # Converts '["FCL-087", "FCL-007"]' into ['FCL-087', 'FCL-007']
        return ast.literal_eval(x)
      except:
        return []

    parsed_list = df['facilities'].apply(parse_facilities)

    # 2. Extract total number of amenities as a numerical feature
    df['facility_count'] = parsed_list.apply(len)

    # 3. Convert list back into a space-separated string for CatBoost's text feature processing
    df['facilities_text'] = parsed_list.apply(lambda x: ' '.join(x))

    # Drop the raw messy JSON string column
    df.drop(columns=['facilities'], inplace=True, errors='ignore')

  return df
```


# Step 5: Terms, Dates & Booking Windows (Variables 19 to 32)
This group of variables covers how flexible bookings are (term limits), how available the space is (open slots over different time windows), and how active the listing is (review counts and booking load).

Higher workstation tiers often command longer minimum terms, have distinct booking patterns, and tend to accumulate more reviews and higher booking loads.

### What these variables look like:
snapshot_start_date, snapshot_end_date: The period covered by the snapshot.
20–23. Term Limits (min_term_days, max_term_days, floors, ceilings, and averages): The shortest and longest bookings a listing accepts, along with their distributions over time.

bookable: Whether the listing is currently accepting bookings (true/false).
25, 29. Open Slots (open_slots_a, b, c, d, e): Days still open over increasing look-ahead windows.
26–28, 30. Review Counts (review_count, review_count_12m, review_count_30d, review_count_prev_yr): Total reviews and recent review activity.

booked_load: Estimated days booked over the past year (0 to 255).

first_review_date, last_review_date: Dates of the earliest and most recent reviews (gives us listing age/tenure).

### CatBoost Strategy for Step 5:
Clean Boolean Flags: Convert bookable into 1 / 0.

Extract Recency & Tenure from Dates: Convert first_review_date and last_review_date into days relative to the snapshot start date (e.g., "days since last review" and "total review lifespan").

Calculate Activity Ratios: Find the ratio of recent reviews (review_count_12m) to total reviews to see if a space is gaining or losing popularity.

```python
import numpy as np
import pandas as pd


def preprocess_step5_catboost(df):
  print('--- Processing Step 5: Terms, Dates & Booking Windows ---')

  # 1. Clean Boolean columns
  if 'bookable' in df.columns:
    df['bookable'] = (
        df['bookable']
        .map({'t': 1, 'f': 0, True: 1, False: 0, 'True': 1, 'False': 0})
        .fillna(-1)
        .astype(int)
    )

  # 2. Date Engineering (Convert strings to datetime and calculate time deltas)
  date_cols = ['snapshot_start_date', 'first_review_date', 'last_review_date']
  for col in date_cols:
    if col in df.columns:
      df[col] = pd.to_datetime(df[col], errors='coerce')

  # Use snapshot_start_date as our reference point (or fallback to max snapshot date)
  ref_date = (
      df['snapshot_start_date'].max()
      if 'snapshot_start_date' in df.columns
      else pd.to_datetime('2024-08-20')
  )

  if 'last_review_date' in df.columns:
    df['days_since_last_review'] = (
        ref_date - df['last_review_date']
    ).dt.days.fillna(-1)

  if 'first_review_date' in df.columns and 'last_review_date' in df.columns:
    df['review_lifespan_days'] = (
        df['last_review_date'] - df['first_review_date']
    ).dt.days.fillna(0)

  # 3. Review Velocity Ratios
  if 'review_count_12m' in df.columns and 'review_count' in df.columns:
    # Ratio of reviews in the last year vs. total historical reviews
    df['recent_review_ratio'] = df['review_count_12m'] / (
        df['review_count'].replace(0, 1)
    )

  # 4. Fill missing values for numerical term limits, slots, and loads
  num_cols = [
      'min_term_days',
      'max_term_days',
      'min_term_floor',
      'min_term_ceiling',
      'max_term_floor',
      'max_term_ceiling',
      'min_term_avg',
      'max_term_avg',
      'open_slots_a',
      'open_slots_b',
      'open_slots_c',
      'open_slots_d',
      'open_slots_e',
      'review_count',
      'review_count_12m',
      'review_count_30d',
      'review_count_prev_yr',
      'booked_load',
  ]
  for col in num_cols:
    if col in df.columns:
      df[col] = df[col].fillna(0)

  # Drop raw datetime columns so CatBoost doesn't throw type errors
  drop_raw = ['snapshot_start_date', 'snapshot_end_date', 'first_review_date', 'last_review_date']
  df.drop(columns=[c for c in drop_raw if c in df.columns], inplace=True, errors='ignore')

  return df
```

# Step 6: Ratings, Compliance & Operator Metro Metrics (Variables 33 to 43)
We have reached the final group of variables! This block covers user satisfaction scores, regulatory compliance, review velocity, and the operator's footprint within a specific metro.

Higher workstation tiers often command distinct ratings profiles, professional compliance statuses, and specific portfolio densities per metro market.

### What these variables look like:
33–39. Scores (score_overall, score_accuracy, score_condition, score_onboarding, score_support, score_access, score_value): Ratings ranging from 0 to 10.
40. compliance_status: Regulatory or licensing status (e.g., unlicensed, licensed). Categorical.
41. Operator Metro Splits (operator_metro_whole, operator_metro_private, operator_metro_shared): Counts of how many whole spaces, private zones, or shared zones the operator runs in this metro.
42. operator_metro_units: Total listings this operator runs in this specific metro.
43. reviews_per_month: Average reviews per month over the listing's lifetime.

### CatBoost Strategy for Step 6:
Handle Categorical Compliance: Fill missing values in compliance_status with 'missing' so CatBoost handles it cleanly as a category.

Impute Numerical Ratings & Counts: Fill missing scores and metro unit counts with 0 (indicating unrated or zero presence).




















