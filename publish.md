1. Merge PRs into main ([test workflow][test] runs), then locally merge main to stable.
3. On stable, run `pnpm version minor` and `git push origin stable --tags`.
4. Release on Github ([publish workflow][publish] runs), then approve for npm release.
5. Squash merge back into main to update version number.