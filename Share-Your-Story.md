## New DB Schema for SYS

We have 6 entities
Story, Question, Answer, Source, Images, Group

Story { ID, User_Id, school_id}

Display_type(radio, text, input, select)}

Answer {Story_id, ques_id, Actual_ans}

Images {Story_id, Image_name,verified_flag}

Question{ID, Desc, group/form, version, data type, display type, options-nullable, is_active} And source (IVRS,Web, etc?)

Group {ID, Array_of_question_id, Version_ID}
