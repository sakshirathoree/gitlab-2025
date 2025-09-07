Great question 🔥 and this one confuses a lot of people when starting with GitLab CI.

---

### 🔹 Why `script:` is a **list**

In `.gitlab-ci.yml`, `script:` is defined as a **YAML array of shell commands**.

Example:

```yaml
build_car:
  script:
    - echo "building"
    - mkdir build
    - echo "car" > build/car.txt
```

This is equivalent to writing a list of commands in a shell script file.

---

### 🔹 What GitLab does under the hood

* GitLab CI takes the commands under `script:`
* Joins them into a temporary **bash/sh script**
* Executes them line by line in the job’s container/VM

So the above YAML basically turns into:

```bash
#!/bin/sh
echo "building"
mkdir build
echo "car" > build/car.txt
```

---

### 🔹 Why not a single string?

You *could* write them as one long string with `&&`, but:

* Lists are cleaner and easier to read
* Each `-` represents a separate command
* If one command fails (non-zero exit), the job stops right there (unless you use `|| true`)

Bad style (hard to read):

```yaml
script: "echo 'building' && mkdir build && echo 'car' > build/car.txt"
```

Good style (cleaner, YAML-native):

```yaml
script:
  - echo "building"
  - mkdir build
  - echo "car" > build/car.txt
```

---

### 🔹 Bonus: Multi-line blocks

If you want more control, you can also use YAML’s multi-line string style:

```yaml
script:
  - |
    echo "building"
    mkdir build
    echo "car" > build/car.txt
```

This still works, but using `-` per command is the most common.

---

⚡ TL;DR:

* `script:` is a list → GitLab turns it into a shell script.
* Cleaner, easier to debug, and each command is executed in order.
* Fails fast on errors unless you explicitly handle them.

---

Do you want me to show you what happens when **one command fails** inside the `script` list vs when you write everything in one line with `&&`? That’s a fun “aha” moment.
