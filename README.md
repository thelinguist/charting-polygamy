# Welcome

This project is very much hot off the press. Check out the UI demo at https://thelinguist.github.io/charting-polygamy

## Contributing

Every pull request runs [Danger](https://danger.systems/js/) with the rules from [`@thelinguist/danger-rules`](https://www.npmjs.com/package/@thelinguist/danger-rules) (configured in `dangerfile.ts`). It comments on the PR and fails the check if the description is empty or an added line leaves a `console.log(`, `debugger` or `.only(` behind. It warns when the title isn't a semantic commit message (semantic-release cuts versions from the squash-merged title), the PR is over 500 lines, source changed without a test, or `package.json` and `pnpm-lock.yaml` changed apart.

To run it locally before pushing (commit first; the PR-only rules are skipped):

```sh
npx danger local --base main
```
