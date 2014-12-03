## Aggregations

### Boundary level aggregations

For each Boundary, we need:
  - No of schools
  - No of preschools
  - No of schools by SEX_CHOICES (Boy, Girl, Co-ed)
  - No of schools by Type (Lower Primary, Higher Primary, Model School)
  - Total Boys
  - Total Girls
  - Total Boys DISE (?)
  - Total Girls DISE (?)
  - Total students per language
  - Library data aggregated to boundary
  - Mid-day meal data aggregated to boundary


## Assessments

For each assessment:
  - for numberic scores, calculate arithmetic mean of scores per school, per school by gender / mt, per boundary by same
  - for grade scores, calculate median of scores per school, per school by gender / mt, per boundary by same
  - for numberic scores, use "piecewise scaling algorithm" to calculate each child's scores on 100
  - for grade scores, calculate 'percentile rank' for each student
  - generate aggregations for these calculated values per school, by gender / mt and per boundary

  
