The overarching goal is to never have a build issue in `main`, since we will always be working in branches and PR’s, and the build in main currently works! However, don't worry if there is accidentally a push into `main` that does mess up the build, we can fix it immediately by reverting that last commit and taking our time to redo it with the right docs

**1. Branch from main with either the GitHub site feature or the command line.**

- To do this in the command line, first pull updates from main with `git pull origin main`, then `git checkout -b new-branch-name main` and you’ll be switched into the new branch automatically.

- Of course, you can also branch from a branch if you want. For example you can branch from `cohen-plot-resource` simply by switching into that branch in the command line with `git checkout cohen-plot-resource` then `pull` updates from the remote of that branch, then run `git checkout -b new-branch-name cohen-plot-resource`

- A side note: If you have edited & unstaged files in your current branch, a branch switch (`checkout`) will be unsuccessful. So you can run `git stash` which takes a snapshot of that branch’s unstaged file changes and gives you a “code” (a short string) that you can write down to use later to `pop` your file changes back into that branch when you return to it. If you never `pop` it doesn’t matter, those stashed changes will not be a hinderance on anything.

**2. Make changes to your new branch and build the site in your branch.**

**3. If the build works, push all files to your branch, including the `docs`. If your build fails, resolve the build conflict _before pushing_ any `docs`.**

**4. Pull changes from `main` into your branch. This can be done as a new PR on GitHub or in the command line. Rebuild the site and commit  and push any new or edited files to your branch.** 

**5. Make a PR into `main` in the GitHub site or the command line.**

During either of the PR's (from `main` to your branch, or from your branch into `main`), if there are conflicts with the build `docs` then you may have to resolve it in the terminal (GitHub will note this in the PR if it is the case).


## Example of merge conflict resolution in the command line

Consider a situation where a branch is initially created from a commit of `main`. After the branch is created, you make changes to documents, build the site, and then attempt to merge `main`'s recent changes back into this branch. Since the initial branching, `main` had been updated in several ways and was rebuilt. This results in merge conflicts between the `docs` dir.

A resolution for the merge conflict is to accept _all conflicting_ `docs` from `main` with the command `git merge -Xtheirs main`. The option `-X` is short for [--strategy-option](https://git-scm.com/docs/git-merge#Documentation/git-merge.txt---strategy-optionltoptiongt). This command still merges the branches "normally", accepting changes from _both_ branches when there is _no merge conflict_ for the files. It only overrides the changes in the branch with `theirs` (for example, `main`) when there is a conflict.

Following this step, add and commit all the new docs you just accepted from the main branch, so `git add .` then `git commit -m "pulled docs from main"` then `git push origin branch-name` and the merge will be executed. Even if the PR was made on the site already, the merge command in the terminal makes the connection that these are the same action in order to close that PR. Pretty cool!

At this point, you have a beautifully merged branch that has all updates from `main`. As a final step, build your website in your branch and add, commit, and push those new `docs`. This rebuilds the entire `docs` folder for a clean build, essentially overwriting the few `docs` that you accepted from `main` with the command `git merge -Xtheirs main`.
