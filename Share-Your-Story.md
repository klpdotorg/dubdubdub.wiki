## New DB Schema for SYS

We have 6 entities
Story, Question, Answer, Source, Images, Group

Story {ID, User_Id nullable, school_id, group_id, verified_flag}

Question_type {multi-select, single-select, text, boolean, etc.}

Answer {Story_id, ques_id, Actual_ans}

Images {Story_id, Image_name,verified_flag}

Question {ID, Desc, data type, question type, options-nullable, is_active}

Group {ID, Version_ID, source, questions (many-to-many)}

Sources {ID, name}