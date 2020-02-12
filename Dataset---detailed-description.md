This dataset is provided by small startup whose product is online courses and tasks for self development and entertainment. Users of this product get access to multiple tasks organized into two types of activities: 
1. Courses - set of tasks for self-development in particular order. User has to complete first task to get access to the next. In most cases, course tasks are represented as an ordered list, but, sometimes, it is possible that there’s a fork. Fork means that user should choose one of multiple possible options for the next task. In this case there will be multiple tasks in the course with the same order value.
2. Social tasks - standalone tasks to complete in collaboration with different users (either as a pair or as a group).

Product is monetized by subscription for particular period, called season. So, there’s a need to calculate some of the metrics by period, and not on a daily basis. Seasons are approx. but not always equal to 4 weeks. To be able to calculate these metrics on a period basis,  there’s one more file added to the data: ‘\\data\\time_periods_df.csv’. Each line of this file contains time period ID (starting from 2, as data was not collected for the very first season), start date and end date.

The most important data is provided in the file ‘\\data\\user_events_df.csv’. Each line of this file contains one user event related to the task taken by particular user. Here is the attribute-level specification for this file:
***
1. date - Timestamp of the event
2. user_id - Unique ID of the user
3. is_course:
   * True - task is part of the course
   * False - task is social task
4. course_name - Unique name of the Course or Social task
5. task_id - Unique ID of the task
6. action_type
   * opened - task description is opened by user
   * started - task is started by the user
   * for_review - task is completed by user and submitted for review
   * done - task is approved by reviewer and considered done
   * skipped - task is skipped by the user
   * rejected - task is rejected by reviewer, so user should submit it one more time
   * matched - user is matched with different user for group tasks
   * cancelled - rare event when task is cancelled systematically
7. order - Task order in the course, for social tasks is always 1
8. is_last - If task is last in the course, for social tasks is always False 
***
