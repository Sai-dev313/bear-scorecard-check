# Does a good Scorecard mean safe dependencies?

A small check I did before applying to the OpenSSF BEAR mentorship (Dec 2026).

## The question
Express is one of the most used web frameworks on npm. Its own OpenSSF Scorecard is strong. But Express pulls in about 28 direct dependencies, and any app using Express inherits their risk too. How do those dependencies score?

## What I looked at
Published Scorecard results from the Scorecard API (api.securityscorecards.dev):
- Express (github.com/expressjs/express), scanned Dec 14, 2026
- escape-html (github.com/component/escape-html), a direct dependency of Express, scanned Nov 30, 2026

## Results

| Check | Express | escape-html |
|---|---|---|
| Overall score | 8.9 / 10 | 2 / 10 |
| Maintained | 10 | 0 (no commits or issues in 90 days) |
| Code-Review | 10 | 0 (0 of last 30 changes reviewed) |
| Security-Policy | 10 | 0 (no policy file) |
| Branch-Protection | error, no score | 0 (not enabled) |
| SAST | 10 | 0 |

## What I noticed
1. **The gap is big.** A project scoring 8.9 depends directly on one scoring 2. Anyone judging Express by its own Scorecard would miss this.
2. **A low score isn't always danger.** escape-html is a tiny, finished library. "Not maintained" may just mean "done". Scorecard can't tell those apart, so a human still has to look.
3. **Missing data is real.** Express's Branch-Protection check returned an internal error about token permissions instead of a score. A dashboard averaging scores would silently skip it.

## Next steps
- Use Syft to list all of Express's dependencies, not just one
- Get the Scorecard result for each and check them against OSV for known vulnerabilities
- Compare how many low-scoring dependencies popular packages carry

Sainath · github.com/Sai-dev313
