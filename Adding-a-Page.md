Add or assign an [Issue](https://github.com/599CD/glossary/issues) so others know you are working on it.

[Fork](https://docs.github.com/en/get-started/quickstart/fork-a-repo) the repo.

Add your content.

Add the [metadata](https://docs.microsoft.com/en-us/contribute/metadata) at the top of the page, although this isn't used currently used, it's good for reference and a great habit if you are contributing to [MS Docs](https://docs.microsoft.com/).

```markdown
---
title: What is a Microsoft Access Database?
description: In this tutorial, you will learn what databases are, in general, and what Microsoft Access is, specifically.
author: alexhedley
---
```

`author` being your GitHub username.

Under the [Articles](https://github.com/599CD/glossary/tree/main/articles) folder locate the section you wish to add to, i.e. [Access](https://github.com/599CD/glossary/tree/main/articles/access).

Create a new markdown (`.md`) file and add your content, if you have an images add them to the subfolder.

Use the [Template](https://github.com/599CD/glossary/blob/main/articles/access/TEMPLATE.md) as a guide.

Add your page to the Table of Contents [toc.yml](https://github.com/599CD/glossary/blob/main/articles/access/toc.yml)

When complete run the site to check everything is working correct, check you can navigate to your new page:

`docfx serve _site`

When committing add the Issue # to your commit so it get's assigned, otherwise manually add it later.

Then create a [PR](https://docs.github.com/en/github/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests#about-pull-requests) (Pull Request) and wait for a review.

When merged the site will be auto-deployed.