<img width="326" height="235" alt="Tv Word" src="https://github.com/user-attachments/assets/1d9e3308-9dd6-46ed-bc03-4d9b25c57204" />
# Bright-TV-Case-Study
# BrightTV User Profiles and Viewership Analysis

## Overview

This project describes a SQL workflow for checking BrightTV user-profile data and joining profile attributes to viewership records.

The supplied source is a PDF containing SQL statements. It does **not** include the source tables, query results, or an exported dataset. Accordingly, this README documents the intended workflow and its limitations; it does not report actual subscriber counts or viewing trends.

## Source tables referenced

- `workspace.default.bright_tv_user_profiles`
- `workspace.default.bright_tv_viewership`

The SQL selects from these tables but does not define or create them.

## Workflow

### 1. Profile checks

The SQL includes checks for:

- A sample of profile records (`LIMIT 10`).
- Duplicate and NULL `UserID` values.
- Total row count and distinct user count.
- Distinct values and selected blank-value counts for gender, race, and province.
- NULL ages and minimum/maximum ages.

The source contains comments indicating a minimum age of 0 and a maximum age of 114. Since the actual result rows are not included, those values should be treated as comments in the SQL—not verified findings.

### 2. Profile preparation

The `user_profiles` common table expression (CTE) derives:

- `Region`: maps blank or literal `None` province values to `Uncategorized`.
- `age_groups`: groups ages into `Infants`, `Kids`, `Teenager`, `Youth`, `Adult`, `Elder`, and `Pensioner`.
- `Race`: maps lowercase `other` and blank values to `None`.
- `Gender`: maps blank values to `None`.
- `email_flag` and `sm_flag`: intended to indicate whether contact details are present.

### 3. Viewership preparation

The `viewership` CTE derives or standardizes:

- Viewer ID using `COALESCE(UserID0, userid4)`.
- Month and date fields.
- Day name and a weekday/weekend classification.
- Standardized channel names for selected aliases.
- Time of day and hour.
- Duration and a screen-time bucket.

### 4. Enrichment join

The final query starts with viewership records and left-joins profile data using the derived viewer ID and profile `UserID`. It selects viewership fields alongside profile attributes such as region, age group, contact flags, race, and gender.

Because it is a left join from viewership, unmatched viewing records remain in the result and will have NULL profile attributes.

## Important review items

1. **Day-of-week field:** `day_of_week` is assigned `TO_CHAR(RecordDate2, 'DD')`. `DD` is a day-of-month number, not a day-of-week value. Use a day-of-week format or function supported by the target SQL engine.
2. **Contact flags:** The conditions use `email IS NOT NULL OR email = ' ' OR email NOT IN ('None')` (and similar logic for social handles). Any non-NULL value—including a blank string or literal `None`—will satisfy the first condition. Normalize blanks and sentinel values before setting the flag.
3. **NULL and blank normalization:** The cleanup rules are inconsistent. For example, race and gender rules do not map NULLs, and province cleanup handles selected string values rather than NULLs.
4. **Age handling:** Ages outside the listed ranges, including NULL ages, may have no `age_groups` value. Confirm that this is expected and validate implausible ages before reporting segments.
5. **Duration buckets:** Confirm the duration field’s type and units. The SQL formats it as a time string and compares strings; numeric duration comparisons are generally safer.
6. **SQL dialect:** The script mixes functions and quoting conventions, including `TO_CHAR`, `TO_DATE`, `DATE_FORMAT`, backticks, and quoted identifiers. Verify compatibility with the target SQL engine before running.
7. **Join quality:** Check whether the profile key is unique and whether viewer IDs from the two source fields use compatible formats. Duplicated profile keys could multiply viewership rows.
8. **Naming:** `Elder` and `Pensioner` are business labels in the query. Confirm that these labels are appropriate for the intended audience.

## Suggested validation before reporting

- Run the profile checks and save their result tables.
- Verify unique-key counts and the number of viewership rows with and without a matching profile.
- Compare row counts before and after the join to detect unexpected multiplication.
- Validate the normalization rules against representative source values, including NULL, empty string, whitespace, and sentinel text.
- Recalculate date and duration fields using functions supported by the chosen SQL engine.
- Add actual query outputs before making claims about user demographics, channel popularity, or viewing behavior.

## Output

The final SQL query is designed to return one row per source viewership record **if** the viewership source has that grain and the profile join key is unique. The supplied document does not establish either condition, so confirm the output grain and row counts when running the query.
