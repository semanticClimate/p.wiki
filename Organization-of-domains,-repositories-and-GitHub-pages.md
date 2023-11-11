semanticClimate makes use of GitHub pages to deploy content to the web. This site explains settings, workflows, strategies and motivations.

## General information on using GitHub pages for this project

- Every repository can be turned into a GitHub page via its "Settings" tab, then "Pages".
- In order to get a GitHub domain to start with, one needs to create a repository called "semanticclimate.github.io". Its existence deploys the content of the repo to GitHub's webspace. 
- The admin of the repo can decide in "Settings > Pages" which branch will be used for deployment. This is the case for all repos that are used with the pages function.

## Strategies for semanticClimate

- The repository structure was set up to be prepared for future sub projects of semanticClimate.
- Therefore there is no relevant content in the repository [semanticclimate.github.io](https://github.com/semanticClimate/semanticClimate.github.io) except for the [`index.html`](https://github.com/semanticClimate/semanticClimate.github.io/blob/main/index.html#L7) that forwards the request to the domain to [a dedicated repository called "p" for "pages"](https://github.com/semanticClimate/p) that hosts the content of the website.
- This strategy makes it possible to host other web content under the top level domain with the name of the repository appending the URL. E.g. `p` is the name of the main site accessible at https://semanticclimate.github.io/p/ and based upon the eponymous repo [p](https://github.com/semanticClimate/p), `docs-experiment` the name of an experiment accessible at https://semanticclimate.github.io/docs-experiment/ and based upon the eponymous repo [docs-experiment](https://github.com/semanticClimate/docs-experiment).

## Branches to deploy from

- For every GitHub pages repository the branch must be set to deploy from. 
- The branch can be set in the respective repo: 
    - For `semanticclimate.github.io` it is `main`. 
    - For `p` it is `gh-pages` because the workflow in the GitHub Action pushes the built artifacts to this branch when finished.

## GitHub Actions

- GitHub Actions is a way to automate operations on the source code in repos.
- For the main site of semanticClimate we use [a workflow file](https://github.com/semanticClimate/p/blob/main/.github/workflows/build.yml) tailored to the needs of the used static site generator 11ty.
- The configuration in that file first builds the static HTML site with the Node-based generator [11ty](https://www.11ty.dev/) and stores the result in a folder called `_site`.
- In the next step the contents of this folder are being pushed to the branch `gh-pages` which GitHub uses to deploy the page.
- In the next step the contents of this folder are being deployed to GitHub webspace under the path `/p`.
- This action runs whenever someone changes files in the `main` branch of the repo `p`.

## Custom domain

- tbd


