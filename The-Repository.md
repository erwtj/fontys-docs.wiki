General information about the repository.

# Repository layout
This repository follows a monorepo structure, mainly done for the sake of convenience. Keeping a single timeline not only provides a better overview, but changes made to one project usually need to reflect in another one (e.g. if the backend changes, the frontend probably needs to change too). Doing this on the same branch or even in the same commit makes the whole process much more manageable.

![Project Overview Diagram](https://github.com/ikno-the-box-guy/fontys-docs/wiki/img/C1-C2.png)

# Cloning the repository
To install/setup anything from this repository you'll have to first download/clone it. This can be done on the GitHub code page or by running the clone command. 
```.sh
git clone https://github.com/ikno-the-box-guy/fontys-docs
```

# Branching
There are only two branches in the entire repository: `dev` and `main`.
All features are made on the dev branch, tested and then merged into main with a pull request. On main the CI/CD pipeline will trigger for testing and deployment. A 'per feature branch' approach was not used since it seems like overkill for such a small project. 

# CI/CD
GitHub Actions is used to first lint, build and test the project before then turning it into a Docker image and pushing it to Docker Hub.