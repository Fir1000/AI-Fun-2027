# Problem 1: Why Keep Conda Environments Separate?

**Student Name:** Nawaf Naseer  
**Student ID:** 681431024  
**Course:** Artificial Intelligence Fundamentals  

---

## Explanation

Installing all Python packages directly into the default `base` environment creates a high risk of dependency conflicts, because different projects often require incompatible versions of Python or core libraries. Maintaining an isolated workspace such as `aiml_env` keeps each project's dependencies self-contained and prevents unintended updates from breaking existing tools or scripts.

In addition, exporting the environment configuration to a file like `environment.yml` ensures reproducibility. Teammates and instructors can recreate the exact same package setup on another machine with a single command, guaranteeing consistent behavior across different systems.
