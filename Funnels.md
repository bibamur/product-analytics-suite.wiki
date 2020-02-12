Funnel is a bar chart where each bar corresponds to a number of users who reached a specific event in the given ordered events sequence. This event sequence is also called funnel. E.g. if [A, B, C, D] is the funnel, to reach the event B user has to have event A and then event B. All intermediate events do not count, i.e. if user executed events are A->C->B then the user only reached the second step in the funnel. Here some more examples:

**Funnel**: [A,B,C,D]  
**User events**:  
1. ACA <- user reached the 1st step
2. ABDC <- user  reached the 3rd step (D didn’t count as it occured before C)
3. AAABBBCCC <- user reached the 3rd step 
4. DCBA <- user reached the 1st step
5. DACBCD <- user reached the 4th step
6. And so on…


Python script ‘\\Funnels\funnels.py’ takes input file ‘\Funnels\\funnels_in_question.csv’ as input and builds the following funnels for a specific time period:
![Funnels for two courses](https://raw.githubusercontent.com/bibamur/product-analytics-suite/master/_Images/Funnels.png)

File ‘\\Funnels\\funnels_in_question.csv’ contains the definition of two funnels for Course 33 and Course 69. 
