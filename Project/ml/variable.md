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






