# API Fetching Process

Currently the app leverages a call to the f5oclock.com site directly.

Moving forward I intend to implement support for a direct call to reddit which will allow for custom calls in the future.

## URLs Examples:

- www.f5oclock.com/getPosts 
- https://www.reddit.com/r/politics/rising.json?sort=new [Current]
- https://www.reddit.com/r/politics/search.json?q=&restrict_sr=on&sort=hot&t=hour


# Internal Models

The JSON Model folder contains the objects which are parsed from the call to API. Currently the only model object we use is a simple `Post` object. This contains all the parsed data from the call such as title of post, upvote count, and other fun stats which we currently do not use fully.