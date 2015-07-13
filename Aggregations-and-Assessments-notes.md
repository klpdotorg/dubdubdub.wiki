## Aggregations

### Boundary level aggregations

For each Boundary, we need:
  - No of schools
  - No of preschools
  - No of schools by SEX_CHOICES (Boy, Girl, Co-ed)
  - No of schools by Type (Lower Primary, Higher Primary, Model School)
  - No of students by Type
  - Total Boys
  - Total Girls
  - Total Boys DISE (?)
  - Total Girls DISE (?)
  - Total students per language
  - Library data aggregated to boundary
  - Mid-day meal data aggregated to boundary

These aggregations are required for all "Boundaries" as well as Assembly, Parliament and Postal boundaries.

Questions:
  - what exactly do we need with library and mdm data?
  - Total students per language -- how to handle? JSON field.


#### Implementation possibilities:

 - Create separate models for BoundaryAggregation, AssemblyAggregation, PostalAggregation with OneToOne mappings to Boundary, Assembly, Postal respectively. They can probably inherit from an abstract BaseAggregation model or so.

 - Add the aggregation data fields to the existing Boundary, Assembly and Postal models.

 - Create an Aggregation model to store all the aggregations with generic foreign keys to either Boundary, Assembly or Postal.

(this gets a bit more complex as the Library data aggregations, etc. would need separate models) - I'm in favour of just having separate models, but that also creates lots of new tables. Would love to hear opinions.

#### Keep in mind:

 - All aggregations should have a foreign key / reference to academic year

## Assessments

For each assessment:
  - for numberic scores, calculate arithmetic mean of scores per school, per school by gender / mt, per boundary by same
  - for grade scores, calculate median of scores per school, per school by gender / mt, per boundary by same
  - for numberic scores, use "piecewise scaling algorithm" to calculate each child's scores on 100
  - for grade scores, calculate 'percentile rank' for each student
  - generate aggregations for these calculated values per school, by gender / mt and per boundary

  
Questions:
  - go through complications between grades and numeric marks
  - what all vectors do we need assessment aggregations by? i.e. by gender, by moi, etc.. ?