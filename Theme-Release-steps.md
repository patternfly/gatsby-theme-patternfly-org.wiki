Steps for releasing a new Theme version:

1. Push to Next & React submodules, using the *gatsby-theme-patternfly-org* branches for each.

2. Push changes to the Theme repo in a new branch.

3. Open a PR for the Theme.

4. Bump version in a separate commit & publish.
    - CI may eventually handle this step.

5. Bump theme number in Next & React to match version number from step 4 above, again on the *gatsby-theme-patternfly-org* branches for each.

6. Commit & push Next & React *gatsby-theme-patternfly-org* branch changes, and open PRs for each.

7. Push to Next & React submodules.