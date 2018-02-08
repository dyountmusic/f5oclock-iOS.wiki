# API Fetching Process

Currently the app leverages a call to the f5oclock.com site directly.

Moving forward I intend to implement support for a direct call to reddit which will allow for custom calls in the future.

URLs Examples:## 

- [Current] www.f5oclock.com/getPosts
- [ ] https://www.reddit.com/r/politics/rising.json?sort=new
- [ ] https://www.reddit.com/r/politics/search.json?q=&restrict_sr=on&sort=hot&t=hour


# Internal Models

The JSON Model folder contains the objects which are parsed from the call to API. Currently the only model object we use is a simple `Post` object.
