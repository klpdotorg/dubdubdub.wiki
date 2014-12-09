## Common
 - Create `TimestampedBaseModel` with fields `created_by`, `updated_at` and inherit from it for *all* the models

## Stories
 - `Question` model has 2 weird fields called `data_type` and `qid`.
 - `Question` and `QuestionType` relationship. Fix confusion between radio/checkbox. Find better ways to save Yes/No.
 - Find better way to save boolean answers in `Answer` model
 - Find better way to save `Question.options`, better than `{yes,no}`
 - Rename `Story` model's fields - `entered_timestamp`, make `date` a `DateField`

## Schools
 - Make School / Boundary Type an ENUM of some sort