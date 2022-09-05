1. Create a branch derived from `master`:

   `git fetch origin && git checkout -b [branch_name] master`


2. Develop in this branch (and write tests)


3. Rebase before pushing, so that you branch is up to date with master:

   `git pull --rebase master`


4. Push your updates with `git push -f`


Then open a Pull Request, a merge on master triggers an immediate deployment in production

