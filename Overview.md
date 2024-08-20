# Workflow

This project uses several methods and products to optimize your workflow.

* Use a version control system (**GitHub**) to track your changes and collaborate with others.
* Use a diagram as code tool (**Mermaid**) to draw any system design or diagram.
* Use a build tool (**Makefile**) to automate your build tasks.
* Use a package manager (**pipenv**) to manage your dependencies.
* Use a testing framework (**pytest**) to automate your testing.
* Use a linter (**check-jsonschema**) to lint the rules YAML file.
* Use a containerization platform (**Docker**) to run your application in any environment.

# Security

This project has the following security.

* The `playpolis` application allows sensitive values to be stored as environment variables with prefix `PS_ENV_`.
  * A `<var_name>` associated with an environment variable `PS_ENV_<var_name>` will use that value.
