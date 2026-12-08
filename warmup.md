# Exercise 11.1: Warm up

Let's assume a team of six developers building a Python web service that is about to be released.

**Linting, testing and building.** In the Python ecosystem linting is usually done with *Ruff*, which has largely
replaced *Flake8* and *Pylint* because it is much faster and also covers import sorting and formatting (it can stand in
for *Black* and *isort*). Static type checks are run with *mypy* or *Pyright*. Tests are almost always written with
*pytest*, with *coverage.py* (or `pytest-cov`) for coverage and *tox* or *nox* when several Python versions have to be
tested. Python is not compiled, so "building" means producing a distributable artefact: a wheel built with `python -m build`
or a tool like *Poetry*, *Hatch* or *uv*, or more commonly for a web service, a Docker image.

**Alternatives to Jenkins and GitHub Actions.** Popular hosted options are GitLab CI/CD, CircleCI, Travis CI,
Bitbucket Pipelines, Azure Pipelines, AWS CodePipeline/CodeBuild, Google Cloud Build and Buildkite (which runs agents
on your own machines). Self-hostable alternatives include TeamCity, Drone/Woodpecker CI, Concourse and GoCD.

**Self-hosted or cloud?** For a team of six I would start with a cloud-based service. There is no server to install,
patch and back up, builds scale automatically, and the free or cheap tiers easily cover a project of this size. A
self-hosted setup becomes attractive when builds need special hardware (GPUs, a lot of memory), when the build minutes
of a hosted plan become expensive, or when code and secrets are not allowed to leave the company network because of
regulation. To make the decision I would want to know: how long and how often builds run, the budget, what the security
and compliance requirements are, whether anyone in the team has time to maintain CI infrastructure, and whether the
rest of the stack (repository hosting, cloud provider) already points towards a specific vendor.
