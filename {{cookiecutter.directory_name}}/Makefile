LANG=en_US.utf-8

export LANG

.PHONY:ecr-login
ecr-login: ## Logs docker in to the root-mirror ECR registry (needs AWS credentials for the services account)
	aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 856965016623.dkr.ecr.us-east-1.amazonaws.com

.PHONY:devdocker
devdocker: ecr-login ## Builds the docker for dev
	docker compose build

.PHONY:lock
lock: ecr-login ## Syncs uv.lock with pyproject.toml, keeping existing pins (also bootstraps it on a fresh checkout)
	/bin/sh -c '\
		trap "docker rm -f {{cookiecutter.project_slug}}-lock-container >/dev/null 2>&1; docker rmi -f {{cookiecutter.project_slug}}-lock-builder >/dev/null 2>&1" EXIT; \
		docker build --build-arg RUN_UV_LOCK=true --target python_packages -t {{cookiecutter.project_slug}}-lock-builder . && \
		docker create --name {{cookiecutter.project_slug}}-lock-container {{cookiecutter.project_slug}}-lock-builder >/dev/null && \
		docker cp {{cookiecutter.project_slug}}-lock-container:/tmp/uv.lock ./uv.lock \
	'

.PHONY:init
init: lock devdocker up setup-pre-commit  ## Initializes the local developer environment

.PHONY: up
up:
	docker compose up --build -d --remove-orphans

.PHONY: down
down:
	docker compose down

.PHONY:clean-pre-commit
clean-pre-commit: ## removes pre-commit hook
	rm -f .git/hooks/pre-commit

.PHONY:setup-pre-commit
setup-pre-commit:
	cp ./pre-commit-hook ./.git/hooks/pre-commit && \
	chmod +x ./.git/hooks/pre-commit

.PHONY:run-pre-commit
run-pre-commit: setup-pre-commit
	./.git/hooks/pre-commit

.PHONY:update
update: down setup-pre-commit  ## Updates all the packages
	docker compose run --rm dev uv lock --upgrade && \
	make devdocker

.PHONY:tests
tests: up
	docker compose run --rm --name {{cookiecutter.package_name}} dev pytest tests {{cookiecutter.project_slug}}

.PHONY:shell
shell:devdocker ## Brings up the bash shell in dev docker
	docker compose run --rm --name {{cookiecutter.package_name}} dev sh

.PHONY:build
build:
	docker compose run --rm --name {{cookiecutter.package_name}} dev rm -rf dist/
	docker compose run --rm --name {{cookiecutter.package_name}} dev uv build

.PHONY:testpackage
testpackage:build
	docker compose run --rm --name {{cookiecutter.package_name}} dev python3 -m twine upload -u __token__ --repository testpypi dist/*
# password can be set in TWINE_PASSWORD. https://twine.readthedocs.io/en/latest/

.PHONY:package
package:build
	docker compose run --rm --name {{cookiecutter.package_name}} dev python3 -m twine upload -u __token__ --repository pypi dist/*
# password can be set in TWINE_PASSWORD. https://twine.readthedocs.io/en/latest/ (note this is the token not your password)

.DEFAULT_GOAL := help
.PHONY: help
help: ## Show this help.
	# from https://marmelab.com/blog/2016/02/29/auto-documented-makefile.html
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | sort | awk 'BEGIN {FS = ":.*?## "}; {printf "\033[36m%-30s\033[0m %s\n", $$1, $$2}'
