Process:

* A question has a set of answers
* A question belongs to one or more questiongroups (QG) via a M2M relation through QuestionGroupQuestion (QGQ).
 - The important part in the relation is the sequence number that particular Question has.

* Assume there are two questions - Question `duplicate` and Question `original`.
* `Duplicate` has a set of answers and it belongs to a QuestionGroup, say `latte`.
* Steps to be followed to merge `duplicate` with `original`:


```
1.  q1 = <Question: Was the school open? - radio> #To be deleted.
2.  q2 = <Question: Was the school open? - checkbox>
3.  qgq = q1.questiongroupquestions_set.get()
4.  qgq.question = q2
5.  qgq.save()
6.  a = q1.answer_set.all()
7.  for i in a:
        i.question = q2
        i.save()

1. "Was the school open?"

Dev:

Belonged to:-
Type: <Question: Was the school open? - radio>
QG: <Questiongroup: web v1>