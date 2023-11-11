semanticClimate makes use of a GitHub pages to deploy content to the web. This site explains settings, workflows, strategies and motivations.

## General information on using GitHub pages for this project

- Every repository can be turned into a GitHub page via its "Settings" tab, then "Pages".
- In order to get a GitHub domain to start with, one needs to create a repository called "semanticclimate.github.io". Its existence deploys the content of the repo to GitHub's webspace. 
- The admin of the repo can decide in "Settings > Pages" which branch will be used for deployment. This is the case for all repos that are used with the pages function.

## Strategies for semanticClimate

- The repository structure was set up to be prepared for future sub projects of semanticClimate.
- Therefore there is no relevant content in the repository [semanticclimate.github.io](https://github.com/semanticClimate/semanticClimate.github.io) except for the [`index.html`](https://github.com/semanticClimate/semanticClimate.github.io/blob/main/index.html#L7) that forwards the request to the domain to [a dedicated repository called "p" for "pages"](https://github.com/semanticClimate/p) that hosts the content of the website.
- This strategy makes it possible to host other web content under the top level domain with the name of the repository appending the URL. E.g. `p` is the name of the main site accessible at https://semanticclimate.github.io/p/ and based upon the eponymous repo [p](https://github.com/semanticClimate/p), `docs-experiment` the name of an experiment accessible at https://semanticclimate.github.io/docs-experiment/ and based upon the eponymous repo [docs-experiment](https://github.com/semanticClimate/docs-experiment).



