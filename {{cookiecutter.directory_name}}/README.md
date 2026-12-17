# {{cookiecutter.package_name}}

{{cookiecutter.package_description}}

## Quickstart
- `make ecr-login` to log docker in to the root-mirror ECR registry (requires AWS credentials for the b.well services account; `make init`, `make lock` and `make devdocker` run it automatically; CI logs in via its own workflow step).
- `make init` to set up the local dev environment. This generates `uv.lock`; commit it (CI builds fail without it).
- `make up` to start the Docker dev stack.
- `make tests` to run tests in the dev container.

## Common Tasks
- `make shell` to open a shell in the dev container.
- `make run-pre-commit` to run linting and formatting hooks.
- `make build` to build the package artifacts.

## Publishing
- Set a token: `export TWINE_PASSWORD=pypi-xxx`
- `make package` to publish to PyPI or `make testpackage` for TestPyPI.

## Project Metadata
- Repo: {{cookiecutter.package_github_url}}
- Author: {{cookiecutter.author}} <{{cookiecutter.author_email}}>
