## Tasks

### Step by step 

#### Step 1: aggregate links to draft

+ Create a draft with links gathered from GitHub PRs, R Weekly Live, Slack #links-api channel posts, Twitter, Reddit, and other sources

> on Saturday or Friday.

#### Step 2: highlight

+ Post a highlight poll the #highlight Slack channel using the shiny app at https://github.com/rweekly/rweekly-highlights (you choose the 10 links for the poll).

> on Saturday or Friday.

#### Step 3: realease 

+ Release a new issue on Monday, by creating a new article in `_posts`. 

This post should be name `YYYY-MM-DD-YYYY-NN` where the three first are the date, the second part being the ID of the release (year + number of the release). The header should be

```
---
title: R Weekly YYYY-NN TITLE
description: Weekly News in the R Community.
image: https://rweekly.org/public/facebook.png
---
```

Just change `YYYY-NN TITLE`

#### Release a new draft 

- copy and rename [for-editor-only-draft.txt](https://github.com/rweekly/rweekly.org/blob/gh-pages/for-editor-only-draft.txt) to draft.md 

__Be careful to migrate "upcoming event" to the new draft__ (if still in the time span)

## Related Tools

### Generate Links from R Weekly Live

talk to @rbot

```
help

live-range-md 2018-12-22 2018-12-31
```

### Generate R Weekly Highlights Poll

https://github.com/rweekly/rweekly-highlights
