## Data Fetching
For this paper we use Github API to get all the information from the projects, we get an API token, which increases the limits of their rate limit, we went through all the projects and we get all the commits and issues, and stores them in JSON files.

### Commits
From commits, we get the `id`, the `message`, the `author`, and the `date` of when the commit was created.

### Issues
From issues, we get the `id`, the `message`, the `author`, the `date`, the `state` (`open` or `closed`), and the `comments`. 

The `comments` are helpful because this is what we will use for sentiment analysis.

## Sentiment Analysis
We read and parse all the issues from the JSON file, each comment inside the issue has a message and an author associate with it, we split the content into words, remove all the special characters and we categorize each word into positive and negative, and with that, we assign a score to the comment.

## Data Hosting

The two JSON files generated in the [Data Fetching](https://github.com/jjzcru/stevens-533/wiki/Approach#data-fetching) section are large, the *issues* file weighing in at 405.7 MB and the *commits* file weighing in at 16.2 MB, making the process of querying data slow because we would need to mount all the data into memory for each request, as well as create a script for each type of query we would like to perform on the data.

To avoid this, we will host that information in a MongoDB instance; because the data is already in JSON, no custom transformation is required, and they have a query language that supports JSON, making it easier and faster to run queries against the data.

## Edge Cases
We use scripting languages to fill in the gaps where the MongoDB query engine cannot obtain the data. These scripts connect to the MongoDB instance, retrieve the JSON, and then perform more complex queries with the data provided.

- [Previous](https://github.com/jjzcru/stevens-533/wiki/Background-and-Motivation)
- [Next](https://github.com/jjzcru/stevens-533/wiki/Experiment-Design)
