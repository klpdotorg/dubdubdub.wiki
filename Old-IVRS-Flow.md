## Intro

There are two types of Schools. One is Pre-School (Anganwadi) and the other is Primary School. The IVRS flow changes based on what kind of school it is. I'm listing down each set of questions as they are asked.

### Common Flow

1. Welcome to Akshara IVRS
1. Ask for Pre or Primary School ID
1. Retrieve school details 
1. Repeat the school id
1. Say the name of school
1. Ask to confirm if it's correct choice
1. If yes, insert call metadata into db
1. Switch to either Pre or Primary School flow based on school type

### Pre-School Flow

1. Answer the following questions with 1 for yes, 0 for no.
   * Is the school open?
   * Is the anganwadi worker present?
   * Is the anganwadi worker teaching the learning materials properly?
   * Are the learning materials visible to the students?
1. Enter the appropriate number for the following question
   * How many students are present approximately?
1. In the following question, press 1 for A, 2 for B, 3 for C
   * How would you rank the pre-school you visited - A, B or C?

### Primary School Flow

1. Answer the following questions with 1 for yes, 0 for no.
   * Is the school open?
   * Is the head master present?
   * Are all the teachers present?
   * Are the toilets clean? 
   * Are the classes being conducted properly?
1. In the following question, press 1 for A, 2 for B, 3 for C
   * How would you rank the pre-school you visited - A, B or C?

### Final Common Flow

1. Save all the answers
1. Thank the user for their time.