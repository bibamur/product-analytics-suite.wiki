Histogram is a useful tool for users segmentation.

Histogram is needed to understand the adoption of the particular feature by the users. E.g. I want to see how often users really engage into social tasks. Average number doesn't give a lot of information as it might be distributed very unequally. So histogram provides real distribution.
For example,I can calculate how many social and course tasks are picked by users.

Python script ‘../hist/hist.py’ contains the code that is generating the histogram for two events:
* Course Task Started
* Social Task Started

Event list is configurable, event conditions can be changed in config depending on the need. Following json snippet represents conditions for the histogram:

```
  "events": [
    {
      "name": "Course Task Started",
      "conditions": {
        "action_type": "started",
        "is_course": true
      }
    },
    {
      "name": "Social Task Started",
      "conditions": {
        "action_type": "started",
        "is_course": false
      }
    }
  ]
```

![Histogram on users who complete certain number of Social tasks ](https://github.com/bibamur/product-analytics-suite/blob/master/_Images/Hist_3_social_all_time.png)

**Note**: Calculation for users that have zero is underestimated. It happens because it is impossible to detect users who bought the product but didn’t generate a single event. To avoid it, it is necessary to add events on user acquisition into the dataset.
