## Deploying manually

1. Add your data to `develop` branch and push it to the repo
2. Open a pull request from `develop` branch to `master` branch
    1. Use "New pull request" button in Github UI
    2. Base branch: `master`, compare: `develop`
    3. Describe what / why are you deploying
3. Wait for all the checks to _pass_:
    - Netlify preview might fail sometimes - it's still OK to merge so long as `build` check passes
4. (optional) Visually inspect deployed preview by clicking on Netlify PR status check
5. Hit "Merge" button

After successful merge, the website will be automatically re-deployed to live domain in the next ~5-10 minutes.

## Scheduled deploys

This repo also includes scheduled [Deploy Github Action](https://github.com/dice-group/dice-website/actions?workflow=Deploy).
It is triggered every Sunday at 00:00 from `master` branch.
This is required to updated papers on the website from `.bib` file since they are statically compiled on every deployment.
