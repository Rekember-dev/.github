## Pre-merge Checklist
- [ ] SERVER, Dev -> Prod only: the server build check on this PR is green. It compiles the server and deploys nothing. See [rekember-deploy Actions](https://github.com/Rekember-dev/rekember-deploy/actions)
- [ ] CLIENT, Dev -> Prod only: a client PR runs no build. Run [Build Client Patch](https://github.com/Rekember-dev/rekember-deploy/actions/workflows/build-client-patch.yml) with **dry_run** ticked, `tag` = `client-dry-test` and `source_ref` = `develop`. The last step says whether a GPF is needed. Nothing is published or uploaded
- [ ] Every asset the changes depend on is committed (not only present in a local folder)
- [ ] Changes have been reviewed by a lead
- [ ] No test, debug, or placeholder files included
