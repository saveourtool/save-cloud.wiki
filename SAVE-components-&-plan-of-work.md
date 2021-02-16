# SAVE-core (CLI tool)
* [ ] Investigate existing test frameworks and configuration options (LIT, kotlin compiler, gcc, ...)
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
* [ ] Describe domain model for projects and their test statistics (Vlad)

## SAVE Backend
* [ ] API endpoint to upload executable and script for its run configuration
* [ ] CRUD for project data, return this data to frontend (Vlad)
* [ ] Monitoring (Actuator + Prometheus)

## SAVE Orchestrator
* [ ] Describe DB schema for event states and execution history
  * Events: Active Agent - ID of test case - Time started - Time finished (nullable) - Status
* [ ] Responds to Agent with batches of test IDs from Database, has some atomics to avoid race condition between multiple Agents.
* [ ] Build base docker images for different test suites; include SAVED in them and set CMD to SAVED
* [ ] Distributed (among containers) test execution - orchestrator should distribute work among workers, monitor and consolidate results
* [ ] Write execution to DB, use this data for consolidation and backups
* [ ] Write Dockerfile for orchestrator image; mount docker socket to communicate with daemon from inside the container: `-v /var/run/docker.sock:/var/run/docker.sock`

## SAVE Frontend
* [ ] initialize it - some template, needed dependencies, kotlin/js support
* [ ] copy frontend resources to backend jar during build (see diktat-demo as an example)
* [ ] create a form to upload executables (or, in general, add your project, via github link or other ways)
* [ ] project view - name, owner or organization, history of tests execution
* [ ] dashboard view - table with all analyzed projects

## SAVE agent (SAVED - SAVE Daemon?)
* [ ] Lightweight process with HTTP API (ktor-native)
* [ ] Runs SAVE CLI inside container (kotlin `platform.posix.system`)
* [ ] Heathbeats to orchestrator (status, percent of tests done from batch)
* [ ] When batch finished - streams data to backend, after 200 starts queryng orchestrator for next batch or Finish command (orchestrator waits for Finish from backend first, responds Wait to client and sets Waiting status in DB for this agent). As soon as backend sends Finish to Orchestrator, it starts responding to agent with either Finish or set of test IDs.
* [ ] Also should send SAVE execution logs (to Orc?) to store them on the box

# Other
## Repo
* [x] code style (diktat, detekt)
* [ ] releases (upload CLI to GH releases, do we need maven central for other artifacts?)
* [ ] automatic deployments via github actions (once we have deployment system)

## Database
* MySQL in Cloud
* Tables:
  * [ ] Projects
  * [ ] Tests execution history
  * [ ] Execution states (written by orchestrator)
## Deployment
* [ ] Docker swarm seems easy enough: shipped with docker out-of-the-box, better than writing own tool. Alternatively: k8s, custom bash script.
* [ ] Prometheus with [Docker swarm SD](https://prometheus.io/docs/guides/dockerswarm/)
* [ ] Grafana