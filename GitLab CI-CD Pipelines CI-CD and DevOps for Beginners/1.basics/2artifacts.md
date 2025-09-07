
### What happens with artifacts

When a job (say build_car) finishes, the GitLab Runner:

- Zips up the files you specified under artifacts.paths (e.g., build/).

- Uploads that archive to GitLab’s internal storage.

- When a downstream job (say test_car) starts, GitLab Runner:

- Downloads the artifacts archive from GitLab storage.

- Extracts it into the job’s working directory ($CI_PROJECT_DIR).

So inside test_car, you’ll see the build/ directory as if it were created there — even though it really came from GitLab’s artifact store.

## Why other jobs can use it

Because artifacts are:

- Persisted after the producing job finishes.

- Fetched and unpacked automatically into the filesystem of jobs that depend on them.

But note:

- Artifacts are per job, not global. Only jobs that are downstream (via stages, dependencies, or needs) can access them.

- By default, artifacts last for the duration of the pipeline (unless you set expire_in).

**Example**

stages:
  - build
  - test

build_car:
  stage: build
  script:
    - mkdir build && echo "chassis" > build/car.txt
  artifacts:
    paths:
      - build/

test_car:
  stage: test
  dependencies:
    - build_car
  script:
    - ls build/         # build_car artifacts restored here
    - grep "chassis" build/car.txt


## do we need to specify dependencies?

🔎 By default (with stages)

If you define stages (build, test, etc.):

Jobs in later stages (e.g. test_car) automatically download all available artifacts from jobs in previous stages.

So in your simple pipeline:

stages:
  - build
  - test


test_car will already get build_car’s artifacts without dependencies:. ✅

🛠️ When dependencies: is useful

If you have multiple upstream jobs producing artifacts, and you only want to fetch from specific ones.

Or if you want to reduce artifact downloads (faster pipelines).

Example:

stages:
  - build
  - test

build_car:
  stage: build
  artifacts:
    paths: [build/]

build_bike:
  stage: build
  artifacts:
    paths: [bike/]

test_car:
  stage: test
  dependencies:
    - build_car    # Only get car artifacts, not bike
  script:
    - ls build/    # ✅ available
    - ls bike/     # ❌ not available

⚡️ With needs:

If you use needs: to let jobs run in parallel across stages,
you must explicitly say artifacts: true to fetch artifacts.

test_car:
  stage: test
  needs:
    - job: build_car
      artifacts: true


✅ Rule of thumb:

Simple stage pipeline? No need for dependencies, artifacts flow automatically.

Multiple artifact producers? Use dependencies to pick.

Using needs: for parallelism? Use needs: artifacts: true


