build_car:
  image: alpine
  script:
    - echo "building the car"
    - mkdir build
    - cd build
    - touch car.txt
    - echo "chassis" > car.txt
    - cat car.txt
    
test_car:
  image: alpine
  script:
  - test -f build/car.txt
  - grep "chassis" build/car.txt


### FAIL: this will fail cuz 

If you don’t define stages, GitLab CI puts all jobs into the default test stage.

- All jobs in the same stage run in parallel (no guarantee which one runs first).

- So test_car may start before or at the same time as build_car, meaning the file never exists when test_car looks for it → failure.

### fix
Stages for ordering → make sure build_car runs before test_car.

like this:

stages:
- build
- test


### FAIL: again it'll fail cuz we don't define artifacts
- Each GitLab job runs in a brand-new, isolated environment (container/VM).

- When build_car finishes, everything it created inside its container (like build/car.txt) is destroyed.

- The next job (test_car) gets a fresh Alpine image with no files from the previous job.

That’s why:

- Even if you define stages (so build_car runs before test_car),

…without artifacts, nothing from the first job is passed along.

## fix

** make use of artifacts. **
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
  script:
    - ls build/         # build_car artifacts restored here
    - grep "chassis" build/car.txt
