## Overview

Messenger Pro commands offer a way to seamlessly execute actions / fetch results from within a conversation

\*[argument] → required argument

[argument] → optional argument

## Commands Documentation

### Define / pronounce word

/word define *[word]

/word pronounce \*[word]

*Currently supports English only, if you find a free API that supports other languages, please open an issue and we'll integrate it*

### Get post from subreddit

/reddit \*[subreddit] [sort]

### Get description from wikipedia

/wikipedia *[language] \*[expression]

*language* must be 2 letters (e.g. en, fr, ar,...)

*expression* the expression to look for (supports spaces)

### Send like

/like [size]

*size* default 1, can be 1 (small), 2 (medium), or 3 (large)

### Send empty message

/empty [rows] [columns]

*rows*, default 1, number of empty rows

*columns*, default 1, number of empty columns
