# GitFlow

[Click Here](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) for a link to an article explaining the git flow process. Read this before continuing 

For this project: 
- **Master** branch is called **Main**
- **Develop** branch is called **Develop**
- **Feature** branches will always start with **feature/** ex `feature/add/foo-bar`
- **Release** branches will always start with **release/** ex `release/v1.0.0` [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
- **Hotfix** branches will always start with **hotfix/** ex `hotfix/v1.0.1` [Semantic Versioning](https://semver.org/spec/v2.0.0.html)

The overall flow of Gitflow is:

1. A **develop** branch is created from **master**
2. A **release** branch is created from **develop**
3. **Feature** branches are created from **develop**
4. When a **feature** is complete it is merged into the **develop** branch
5. When the **release** branch is done it is merged into **develop** and **master**
6. If an issue in **master** is detected a **hotfix** branch is created from **master**
7. Once the **hotfix** is complete it is merged to both **develop** and **master**
