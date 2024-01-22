# Introduction

Welcome to the Freedom in Christ Church workspace! We're glad to have you 🫶

This repository is a [monorepo](https://semaphoreci.com/blog/what-is-monorepo) which holds multiple projects in the same repository. Currently, there are 2 projects in this monorepo:

1. the main FCC website -- [fcccanada.ca](https://fcccanada.ca)
2. the [FCC CMS site](https://cms.fcccanada.ca) (content management system) that holds various FCC content (sermon data, praise and worship schedule data, etc.)

# Getting Started

To get started with this repo, please clone this repo in your terminal with the following command: 

```git
git clone git@github.com:n9d0g/fcc.git
```

After you have cloned the repository, run these commands to get your local development server running:

```git
> npm install
> npm run dev
```

Since this repo is a monorepo, this will run both the FCC site dev server on `localhost:42069`, and also the CMS dev server on `localhost:6969`.

If you run into any issues with getting your local dev server started, please contact the repository owner [Nathan Lardizabal](https://njil.dev).

## Branching Model
This repository uses the `main` branch as the production branch, and there are branch protections set in place so that you cannot push commits  directly to the `main` branch.

# Roadmap / Tasks
To view the upcoming tasks for the corresponding projects, please navigate to the FCC project page [here](https://github.com/users/n9d0g/projects/1). If you don't have access to this project, please contact the repository owner [Nathan Lardizabal](https://njil.dev).

# fcccanada.ca
To view all information regarding this project, please [navigate to the fcccanada page](https://github.com/n9d0g/fcc/wiki/fcccanada.ca) on the sidebar 😌

# cms.fcccanada.ca
To view all information regarding this project, please [navigate to the CMS page](https://github.com/n9d0g/fcc/wiki/cms.fcccanada.ca) on the sidebar 😌