# SAVE-core (CLI tool)
* [ ] calculate text diff from kotlin/native
* [ ] ktoml
* [ ] Describe types of test scenarios
* [ ] Create CLI tool
## Choose diff tool
Possible options:
* GNU diff via cinterop (?)
* [google-diff-patch](https://github.com/google/diff-match-patch/tree/master/cpp) (looks *awfully bad*, cpp version is bound to Qt for some reason)
* Write custom library (Myers algorithm seems like a pretty straightforward dynamic programming algorithm)

# SAVE Cloud
## SAVE common
* [ ] Describe domain model for projects and their test statistics

## SAVE Backend
* [ ] API endpoint to upload executable and script for its run configuration
* [ ] CRUD for project data, return this data to frontend
* [ ] Build base docker images for different test suites
* [ ] Distributed (among containers) test execution - orchestrator should distribute work among workers, monitor and consolidate results

## SAVE Frontend
* [ ] initialize it - some template, needed dependencies, kotlin/js support
* [ ] copy frontend resources to backend jar during build (see diktat-demo as an example)
* [ ] create a form to upload executables
* [ ] project view - name, owner or organization, history of tests execution
* [ ] dashboard view - table with all analyzed projects

## SAVE agent (SAVED - SAVE Daemon?)
* [ ] Lightweight process with HTTP API
* [ ] Runs SAVE CLI inside container

# Other
## Repo
* [ ] code style (diktat, detekt)

## Database
## Deployment