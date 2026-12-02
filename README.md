# shop-api

A **deliberately rotten** little Express application of a sandbox organisation. It exists to test an orchestrator of coding agents end to end:
find the problems, fix them, merge, deploy to a test machine, verify.

> Never reuse anything from this repository. Everything wrong in it is wrong on purpose. See [SCENARIOS.md](SCENARIOS.md).

```bash
npm install
npm test
npm start            # http://localhost:3000/health
docker compose up -d --build   # http://localhost:3100/health
```

## Dependency audit (security update)

`npm audit` flagged two critical findings in direct dependencies; both have a fixed version, so no library replacement was needed:

| Package | Before | After | Advisory |
|---|---|---|---|
| lodash | 4.17.4 | 4.18.0 | prototype pollution, command/code injection, ReDoS (fixed from >4.17.23) |
| minimist | 0.0.8 | 0.2.4 | prototype pollution (GHSA-vh95-rmgr-6w4m, GHSA-xvch-5gv4-984h; fixed from >0.2.3) |

Minimum fixing versions were used. Other findings (express, mocha, eslint transitive deps) were not addressed because they need major upgrades. `npm test` passes (4 tests) and the Docker image (node:22-alpine) builds and answers on /health.
