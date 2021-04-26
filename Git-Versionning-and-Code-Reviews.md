## Git Versionning and Code Reviews

### Trunk based development 
For each project, ww should follow these standards :

- Most of the work should be done on `master`.
- A `feature` branch should be created for new additions (features etc...).
- A `fix` branch should be created for fixing bugs.
- Create a `tag` for each released version on `master`.

To work with trunk base development from CLI you can directly use `git` and respect of the methodology (feature, fix, master...) 

Here's two good read about Trunk based development workflow :

- [https://trunkbaseddevelopment.com/](https://trunkbaseddevelopment.com/) from [Paul Hammant](https://devops.paulhammant.com/), creator of TBD.
- [https://cloud.google.com/solutions/devops/devops-tech-trunk-based-development](https://cloud.google.com/solutions/devops/devops-tech-trunk-based-development) from Google

### Pull Requests

Following [Trunk Based Development](https://www.notion.so/Codings-Standards-a91a484a14254aadabf4bf25dcc11d87) methodology, for each modification (bugs, features etc...), a developer will work on a `feature` or `fix` branch created from `master`. After work is done, developer will create a **Pull Request** to tell others team members about changes you want pushed to `master`. This lets everybody involved know that they need to [review the code](https://www.notion.so/Codings-Standards-a91a484a14254aadabf4bf25dcc11d87) and merge it. Each pull request should follow all the [DOD](https://www.notion.so/Codings-Standards-a91a484a14254aadabf4bf25dcc11d87) (definition of done).

Good reads :

- [https://help.github.com/articles/about-pull-requests/](https://help.github.com/articles/about-pull-requests/)
- [https://www.atlassian.com/git/tutorials/making-a-pull-request](https://www.atlassian.com/git/tutorials/making-a-pull-request)


### Code Review

After creating a [Pull Request](https://www.notion.so/Codings-Standards-a91a484a14254aadabf4bf25dcc11d87), team members will be able to review it.

It is intended to :

- Check if requirements are fully implemented
- Check if it pass the [DOD](https://www.notion.so/Codings-Standards-a91a484a14254aadabf4bf25dcc11d87) (definition of done)
- Find mistakes/logic errors
- Improve the code quality
- Run automated checks (CI, style, tests...)
- Have an average of 500 changes (1000 changes maximum)

Also it will :

- **Share knowledge and opinions**!
- Mentor newer engineers

Pull requests **should** be reviewed latest 8 working hours later. If you feel that a PR is stuck, please reach out to @Francois-Julien Alcaraz.

`master` branch is **restricted** for push. Push to these branches should always being from a pull-request, not manually

Good reads :

- [https://medium.com/@palantir/code-review-best-practices-19e02780015f](https://medium.com/@palantir/code-review-best-practices-19e02780015f)
- [https://www.atlassian.com/agile/software-development/code-review](https://www.atlassian.com/agile/software-development/code-review)s

### Definition of Done

1. Code is peer-reviewed and merged, including following quality checks :

- Code lints without warnings or errors
- Code compiles without warnings or errors (if it's a compiled platform, ex: Flutter)
- PR title contains the Clubhouse task/subtask ID (if available)
- README.md file is modified if you introduced any changes on the installation and/or instructions to run the project.
- You have agreed with the team any changes regarding the architecture of the project (if architecture changes)
- You have agreed with the team and PO any additions of an [open source dependency](https://www.notion.so/Codings-Standards-a91a484a14254aadabf4bf25dcc11d87) to the project (if dependency addition)

2. Code is continuously deployed to staging environment via CI pipeline

3. Work Item is tested against acceptance criteria in QA (if any)

4. Code sign-off by Peers

- **You can't merge your own PR unless someone approves it. It's always good to have second opinion.**
- merged branches should be deleted from the remote

# Conventions

## Rules

### Pull Requests Descriptions

All pull requests description follows our template (find it in .github/ folder)

### Pull Requests Merging type

All pull requests are merged into `master` using squash and merge

Good reads:

- [https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-request-merges#squash-and-merge-your-pull-request-commits](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-request-merges#squash-and-merge-your-pull-request-commits)

### Pull Requests and commit naming

- Each pull requests title should include a **[clubhouse-tasknumber]** and a **subject**

`[chClubhouse-tasknumber] <subject>`

- **chClubhouse-tasknumber** should be the task number from the clubhouse ticket you are working (if available) with the prefix `ch`
- **subject** shoud follow [commit conventions](https://www.conventionalcommits.org/en/v1.0.0/) with a **type** (`feat`, `style`, `refactor`...) followed by a **description**
- Each commit should follow [commit conventions](https://www.notion.so/Codings-Standards-a91a484a14254aadabf4bf25dcc11d87) with a **type** (`feat`, `style`, `refactor`...) followed by a **description**

To keep the git history clean. While being squash, **the commit title will be equal to the pull request title**

This allows the message to be easier to read on Github as well as in various git tools and produces a nice, neat commit log ie:

```markdown
[ch234] style: add style config and refactor to match
[ch236] [ch678] fix: JF only override publicPath when served by webpack
[ch239] style: replace eslint-config-airbnb
[ch232] feat: allow user to configure webpack stats output
devops: add fastlane
refactor: remove unused librairies
```

### Branch Name

Feature branches should be named according to scheme: **{TYPE}/ch{CLUBHOUSE-TASKNUMBER}-{SHORT DESCRIPTIVE NAME}**

Where:

- {TYPE} is a type coming from [commit conventions](https://www.notion.so/Codings-Standards-a91a484a14254aadabf4bf25dcc11d87) :
    1. **fix:** a commit of the *type* `fix` patches a bug in your codebase (this correlates with **`[PATCH](http://semver.org/#summary)`** in Semantic Versioning).
    2. **feat:** a commit of the *type* `feat` introduces a new feature to the codebase (this correlates with **`[MINOR](http://semver.org/#summary)`** in Semantic Versioning).
- ch{CLUBHOUSE-TASKNUMBER} is task number from Clubhouse (if available) with the prefix `ch`
- {SHORT DESCRIPTIVE NAME} is short descriptive name

Branch name examples:

```markdown
feat/ch211-login-form
fix/ch224-button-width
refactor/delete-unused-widgets
style/change-indent-rule
devops/ch768-add-android-build
```
