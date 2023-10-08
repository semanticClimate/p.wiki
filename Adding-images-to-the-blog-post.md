## 1. Adding images to the Assets Folder
Before we embed the images in the blog or any posts on the website, we'll need to add them to the [Images](https://github.com/semanticClimate/p/tree/main/static/img) folder. 
## 2. Embedding images in the blog post. 

Navigate to the blog post in the [posts](https://github.com/semanticClimate/p/tree/main/en/posts) folder. 

For example, let's take [Climate Knowledge Hunt Hackathon Report post](https://github.com/semanticClimate/p/blob/main/en/posts/climate_knowledge_hunt_event_may_23_report.md). The file contains the FrontMatter and content as shown below: 

```
---
title: Event Report | Climate Knowledge Hunt Hackathon May 2023
date: 2023-05-27
description: Missed the event? Here's what we did on the hack day...
author: the team
tags:
  - event report
  - outreach
---

#semanticClimate Team and Gitanjali Yadav's Computational Biology Lab hosted Climate Knowledge Hunt Hackathon on 2023-05-19 at NII Board Room. We had about 20 in-person and 7 online participants. 


## Hack session

<img src='{{ "/static/img/semanticClimate_breakout_01.jpeg" | url }}'>
<img src='{{ "/static/img/semanticClimate_breakout_03.jpeg" | url }}'>

```
To this, you can add the images using this HTML code: 

```
<img src='{{ "/static/img/semanticClimate_breakout_01.jpeg" | url }}'>
```

The syntax shown rewrites the path for the local and the GitHub environment.


## Climate Knowledge Hunt Hackathon May Edition 2023 Report 
Here's how the page would look like: https://semanticclimate.org/p/en/posts/climate_knowledge_hunt_event_may_23_report/