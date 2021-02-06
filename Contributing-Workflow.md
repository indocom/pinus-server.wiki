To start contributing, follow the workflow below:

1. Check out to `main` and pull the latest changes with `git pull`.

2. Create a new branch with the format `<epic>/<issue>` with _snake_case_ naming. \
Example: `cms/fix-create-duplication`

3. After finishing your changes, test it out thoroughly. After you are satisfied with it, remember to run the `yarn lint` to catch formatting errors.

3. When committing, write your commit message with _imperative mood_ (see: [How to write a Git commit message](https://chris.beams.io/posts/git-commit/)). \
You can also prefix your commit message with the epic. \
Example: `CMS: Fix duplication bug in Create API`, `Fix CMS Create duplication bug`.

> Most of the time, we don't need to use the commit body. Just a single line of text describing your work is enough. Don't make it too long!

4. Create a PR with good title naming. This should be similar in style as the commit message.

5. In the PR body, link the issue number related to the PR with the keyword `resolves` or `fixes`. Example: `Resolves #20`.

6. Request reviews to the maintainers.