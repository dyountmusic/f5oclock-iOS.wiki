# API Fetching Process

Currently the app leverages a call to the reddit API directly.

## URLs Examples:

- www.f5oclock.com/getPosts 
- https://www.reddit.com/r/politics/rising.json?sort=new [Current]
- https://www.reddit.com/r/politics/search.json?q=&restrict_sr=on&sort=hot&t=hour


# Internal Models

The JSON Model folder contains the objects which are parsed from the call to API. Currently the only model object we use is a simple `RedditPost` object, which to be properly parsed, lives inside of about four data/object wrappers. This contains all the parsed data from the call such as title of post, upvote count, and other fun stats which we currently do not use fully.