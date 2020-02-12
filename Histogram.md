Histogram is a useful tool for users segmentation.

Histogram is needed to understand the adoption of the particular feature by the users. E.g. I want to see how often users really engage into social tasks. Average number doesn't give a lot of information as it might be distributed very unequally. So histogram provides real distribution.
For example,I can calculate how many social tasks are picked by users:

Python script ‘\\Tools_for_user_cohorts\\histogram_and_scatter.py’ contains the code that is generating the histogram for two events:
* Course task started
* Social task started

Event is configurable, event conditions can be changed depending on the need. Following code snippet represents conditions for the Social task event:

```
event_1_key = 'Social tasks done'  
event_1 =  
   {  
      'is_course': False # This parameter being False means that this event represents Social task  
      'action_type': 'done'  
   }  
```

There are 2 variations on how the events population is picked are implemented:  
1. All user events in the dataset (on previous screenshot)
2. All user events in her first time period - this is needed to understand what experience users get during their first time period (see below) 

![Histogram on users who complete certain number of Social tasks ](https://github.com/bibamur/product-analytics-suite/blob/master/_Images/Hist_3_social_all_time.png)

**Note**: Calculation for users that have zero is underestimated. It happens because it is impossible to detect users who bought the product but didn’t generate a single event. To avoid it, it is necessary to add events on user acquisition into the dataset.
