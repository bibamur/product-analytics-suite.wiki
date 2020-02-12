Bivariate analysis is used to visually represent dependency between two variables. For example, I want to use the same data as for [Histogram](https://github.com/bibamur/product-analytics-suite/wiki/Histogram), and build the scatter plot to represent the dependency between Social tasks and Course tasks taken by users. E.g. if I have a user who accomplished 5 social tasks and 20 Course tasks, she will be represented as a dot (5,20) on the scatter plot. If I have 50 users with the same number, this should be represented by a bigger size of the dot. 

For example, I want to understand, do I have some user clusters who primarily specialize on Social or Course tasks. Here is the scatter plot I got for all time events:
![Scatter plot showing dependency between number of Social tasks vs Course tasks taken](https://github.com/bibamur/product-analytics-suite/blob/master/_Images/Scatter.png)

Generally, it is possible to conclude that the same users who engage into Social tasks tend to  engage into Course tasks. We cannot really differentiate any user clusters (except ‘cluster’ around zero that represents not activated users).
