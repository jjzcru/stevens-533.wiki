## Is the project alive?
We are going to use **time** as the basis to which we are going to attach the metrics, if we see an increase over time around a project we could say that a project has an active community and the contributions, which could be issues or commits, are increasing over time, otherwise, if we see a decline we can see how steep this decline is, and raise that so the contributor takes that into consideration.

### Trend of commits over the years
We use the following [data set](https://github.com/jjzcru/stevens-533/blob/main/final/data/trend-of-commits-over-the-years.csv):
#### Commits group by year

|Year                 |Commits|Type   |
|---------------------|-------|-------|
|2013                 |1417   |react  |
|2014                 |1941   |react  |
|2015                 |2656   |react  |
|2016                 |1874   |react  |
|2017                 |1659   |react  |
|2018                 |1014   |react  |
|2019                 |2134   |react  |
|2020                 |1081   |react  |
|2021                 |778    |react  |
|2013                 |0      |vue    |
|2014                 |0      |vue    |
|2015                 |0      |vue    |
|2016                 |1511   |vue    |
|2017                 |966    |vue    |
|2018                 |311    |vue    |
|2019                 |282    |vue    |
|2020                 |63     |vue    |
|2021                 |73     |vue    |
|2013                 |0      |svelte |
|2014                 |0      |svelte |
|2015                 |0      |svelte |
|2016                 |408    |svelte |
|2017                 |1558   |svelte |
|2018                 |1288   |svelte |
|2019                 |2280   |svelte |
|2020                 |520    |svelte |
|2021                 |445    |svelte |
|2013                 |0      |angular|
|2014                 |316    |angular|
|2015                 |3367   |angular|
|2016                 |2613   |angular|
|2017                 |3001   |angular|
|2018                 |3253   |angular|
|2019                 |4157   |angular|
|2020                 |3122   |angular|
|2021                 |2278   |angular|

#### Commits group by year (Chart)
![Trend of commits over the years](https://github.com/jjzcru/stevens-533/raw/main/final/sections/images/trend-of-commits-over-the-years.png)

When it comes to React, the number of commits increased for the first three years of its existence but has since declined, whereas the rate of commits for Angular has been increasing since its inception in 2015.

Vue and Svelte are the two newest frameworks as of 2016, and while Vue's contribution has been more stable in recent years, Svelte appears to outpace Vue regularly.

Even though React is the only project that has a declining trendline we don't think that is dying, if we take a look at the table provided in the section [Current state of the world](https://github.com/jjzcru/stevens-533/wiki/Background-and-Motivation#current-state-of-the-world), React is used by 7.6 million projects.

We can't take react outside of the context in which it was born, inside Facebook, to standardize the way that developers create user interfaces, we attribute this decline to the maturity of the framework, using the [Capability maturity model](https://www.geeksforgeeks.org/software-engineering-capability-maturity-model-cmm/), tell us that the project is at level 5, and their focus right now is to improve performance while keeping the stability of the project.

### Trend of opened issues over the years
While the previous trend emphasizes how the community interacts with the project, issues are the social component in open source, at least on GitHub.

In the chart below, we used the same approach as before: we took all the data where the issues were open, grouped them by year, and put the projects next to each other to get any insights; below, we have a chart that depicts a summary of the issues over the years, and we used the following [data set](https://github.com/jjzcru/stevens-533/blob/main/final/data/trend-of-open-issues-over-the-years.csv).

#### Open issues over the years

|Year|Issues|Type   |
|----|------|-------|
|2013|775   |react  |
|2014|2017  |react  |
|2015|2928  |react  |
|2016|2877  |react  |
|2017|3236  |react  |
|2018|2522  |react  |
|2019|3222  |react  |
|2020|2712  |react  |
|2021|2219  |react  |
|2013|51    |vue    |
|2014|610   |vue    |
|2015|1168  |vue    |
|2016|2319  |vue    |
|2017|2719  |vue    |
|2018|1904  |vue    |
|2019|1610  |vue    |
|2020|845   |vue    |
|2021|506   |vue    |
|2013|0     |svelte |
|2014|0     |svelte |
|2015|0     |svelte |
|2016|236   |svelte |
|2017|826   |svelte |
|2018|862   |svelte |
|2019|2235  |svelte |
|2020|1607  |svelte |
|2021|1065  |svelte |
|2013|0     |angular|
|2014|347   |angular|
|2015|5872  |angular|
|2016|7543  |angular|
|2017|7505  |angular|
|2018|6604  |angular|
|2019|6529  |angular|
|2020|5354  |angular|
|2021|3645  |angular|

#### Open issues over the years (Chart)
![Open issues over the years](https://github.com/jjzcru/stevens-533/raw/main/final/sections/images/trend-of-open-issues-over-the-years.png)

From the chart we can see that angular has the most active community overall, from react we can see that we have an increasing trendline over the years, which contrast with the decline that it's perceived from the previous trend, which helps with the assumption that we make before that commit's alone are not a single representative metric that provides \textit{liveliness} to a project, Vue has a slight increase over the years and has the same trend behavior that was displayed in the previous trend, svelte seems to have an increase trendline as well, surpassing Vue community in the last 3 years.

This could indicate that, in general, all of these communities are relatively active, implying that the project is socially active.

### Trend of unique contributors per year
We have already seen how many contributions a project received in the form of commits and how the community interacts with one another, now we will see how big the community is by the number of unique developers who contribute to the project, and we will use the following [data set](https://github.com/jjzcru/stevens-533/blob/main/final/data/trend-of-unique-contributors-per-year.csv).

#### Unique contributors per year

|Year|Users|Type   |
|----|-----|-------|
|2013|92   |react  |
|2014|267  |react  |
|2015|400  |react  |
|2016|362  |react  |
|2017|341  |react  |
|2018|190  |react  |
|2019|139  |react  |
|2020|160  |react  |
|2021|85   |react  |
|2013|0    |vue    |
|2014|0    |vue    |
|2015|0    |vue    |
|2016|65   |vue    |
|2017|130  |vue    |
|2018|110  |vue    |
|2019|54   |vue    |
|2020|25   |vue    |
|2021|28   |vue    |
|2013|0    |svelte |
|2014|0    |svelte |
|2015|0    |svelte |
|2016|14   |svelte |
|2017|34   |svelte |
|2018|47   |svelte |
|2019|224  |svelte |
|2020|122  |svelte |
|2021|128  |svelte |
|2013|0    |angular|
|2014|21   |angular|
|2015|199  |angular|
|2016|281  |angular|
|2017|276  |angular|
|2018|369  |angular|
|2019|392  |angular|
|2020|335  |angular|
|2021|238  |angular|


#### Unique contributors per year (Chart)
![Open issues over the years](https://github.com/jjzcru/stevens-533/raw/main/final/sections/images/trend-of-unique-contributors-per-year.png)

From the chart we can see a decline in React from 2015 to 2021, it could be because at the beginning more developers were joining but with the pass of time the community was getting more mature and the contributions got centralized which coincide with the trend of commits over the years, angular has received an increase in unique contributors each year which is a sign that the amount of developers is growing, svelte has seen an increase in the last years and Vue has received a fairly increase of contributors since it's inception.

## What is the overall sentiment of the project?
Using the following [data](https://github.com/jjzcru/stevens-533/blob/main/final/data/overall-sentiment.csv), we will now assess each project's positive and negative sentiments.

| |Positive|Negative|
|------|--------|--------|
|React |162415  |113892  |
|Vue   |44901   |23821   |
|Svelte|35965   |21948   |
|Angular|280779  |174500  |

We will see a chart below showing the percentage of positive and negative words used in each project.

![React Words](https://github.com/jjzcru/stevens-533/raw/main/final/sections/images/react-words.png)

In this chart we can see that react has more positive (162,415) words that represent 58.8% compared to the negative (113,892) words, which represent 41.2%.

![Angular Words](https://github.com/jjzcru/stevens-533/raw/main/final/sections/images/angular-words.png)

In the case of angular, we have a more positive community than react with 280,779 positive words, which represents 61.7%, compared with the 174,500 negative words which represent 38.3%.

![Svelte Words](https://github.com/jjzcru/stevens-533/raw/main/final/sections/images/svelte-words.png)

Next, we have svelte with 35,965 positive words that represent 62.1% and 21,948 negative words that represent 37.9%.

![Vue Words](https://github.com/jjzcru/stevens-533/raw/main/final/sections/images/vue-words.png)

Vue has a total of 44,901 positive words, 65.3%, and 23,821 negative words, 34.7%.

This data suggests that all communities are positive in general, but there are significant differences between them. We will now display the most frequently used words, the top 20, using words clouds, and for each project, we will see if it gives us an indication of what the community looks like.

| Project | Word Cloud|
|------|--------|
|React |<img alt="React cloud words" src="https://github.com/jjzcru/stevens-533/raw/main/final/sections/images/react-word-cloud.png" width="200"/> |
|Angular |<img alt="Angular cloud words" src="https://github.com/jjzcru/stevens-533/raw/main/final/sections/images/angular-word-cloud.png" width="200"/> |
|Vue |<img alt="Vue cloud words" src="https://github.com/jjzcru/stevens-533/raw/main/final/sections/images/vue-word-cloud.png" width="200"/> |
|Svelte |<img alt="Svelte cloud words" src="https://github.com/jjzcru/stevens-533/raw/main/final/sections/images/svelte-word-cloud.png" width="200"/> |

From the word clouds, we can see that the most used words are **Like** and **Please**, and most uses get used across multiple projects like **thanks**, **thank**, **good**, **no**, **problem**, which suggest that there are no specific words that difference one community from another and overall all the communities are positive because if we take a look at the negative words are words like **no**, **danger** or **problem** which could for fixing a particular problem.

- [Previous](https://github.com/jjzcru/stevens-533/wiki/Experiment-Design)
- [Next](https://github.com/jjzcru/stevens-533/wiki/Analysis)



