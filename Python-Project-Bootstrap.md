⚠️⚠️⚠️ THIS IS NOT IN PLACE (see [#16](https://github.com/openzim/overview/issues/16)) ⚠️⚠️⚠️

**Repository Layout**

This layout is very similar but not identical to the `hacth new` one.

```
├── .github
│   └── workflows
│       │── QA.yaml
│       │── Publish.yaml
│       └── Tests.yaml
├── .gitignore
├── .pre-commit-config.yaml
├── CHANGELOG.md
├── LICENSE
├── README.md
├── pyproject.toml
├── src
│   └── package_name
│       │── __about__.py
│       └── __init__.py
└── tasks.py
└── tests
```

## Versioning

We use [semantic versioning](https://semver.org/) for published software. _Internal tools_ (Web projects) are deployed off the main branch and are version-less.

## `.github/workflows/QA.yml`

```yaml
name: QA

on:
  pull_request:
  push:
    branches:
      - main

jobs:
  check-qa:
    runs-on: ubuntu-22.04

    steps:
      - uses: actions/checkout@v3.5.3

      - name: Set up Python 3.11
        uses: actions/setup-python@v4.6.1
        with:
          python-version: "3.11"
          architecture: x64

      - name: Install dependencies (and project)
        run: |
          pip install -U pip
          pip install -e .[lint,scripts]

      - name: Check black formatting
        run: inv lint-black

      - name: Check ruff
        run: inv lint-ruff

```

### `.github/workflows/Publish.yaml`

```yaml
name: Build and upload to PyPI

on:
  release:
    types: [published]

jobs:
  publish:
    runs-on: ubuntu-22.04
    permissions:
      id-token: write  # mandatory for PyPI trusted publishing

    steps:
      - uses: actions/checkout@v3.5.3

      - name: Set up Python 3.11
        uses: actions/setup-python@v4.6.1
        with:
          python-version: "3.11"
          architecture: x64

      - name: Build packages
        run: |
          pip install -U pip build
          python -m build sdist wheel

      - name: Upload to PyPI
        uses: pypa/gh-action-pypi-publish@v1.8.6
        # dont specify anything for Trusted Publishing
        # https://docs.pypi.org/trusted-publishers
        # with:
        #  # Using token
        #  user: __token__
        #  password: ${{ secrets.PYPI_API_TOKEN }}
        #
        #  # Using token on test index
        #  password: ${{ secrets.PYPI_TEST_API_TOKEN }}
        #  repository_url: https://test.pypi.org/legacy/

```

## `.github/workflows/Tests.yml`

```yaml
name: Tests

on:
  pull_request:
  push:
    branches:
      - main

jobs:
  run-tests:
    strategy:
      matrix:
        os: [ubuntu-22.04]
        python: ["3.10", "3.11"]
    runs-on: ${{ matrix.os }}

    steps:
      - uses: actions/checkout@v3.5.3

      - name: Set up Python ${{ matrix.python }}
        uses: actions/setup-python@v4.6.1
        with:
          python-version: ${{ matrix.python }}
          architecture: x64

      - name: Install dependencies (and project)
        run: |
          pip install -U pip
          pip install -e .[test,scripts]

      - name: Run the tests
        run: inv cov --args "-vvv"

      - name: Upload coverage report to codecov
        if: matrix.python == '3.11'
        uses: codecov/codecov-action@v3
        with:
          token: ${{ secrets.CODECOV_TOKEN }}

      - name: Ensure we can build targets
        if: matrix.python == '3.11'
        run: |
          pip install build
          python3 -m build

```

## `.gitignore`

Git ignore is built from [gitignore.io](https://www.toptal.com/developers/gitignore) so it's reproducible. We use the `Python` and `macOS` recipes at least.

Should there be additional changes, those are included at the beginning of the file, before the gitignore.io comment. A comment explains the purpose of the change.

Should a change be necessary at the bottom of the file, it is mentioned at the beginning of the file.

Sample: https://www.toptal.com/developers/gitignore/api/python,macos

## `.pre-commit-config.yaml`

[pre-commit](https://pre-commit.com/) shared configuration to help ensure commits are linted properly.

Although ruff handles trailing whitespaces and EOF checking and fixing, those are very common mistakes which doesn't require much thinking.
It's thus more convenient to keep them than inspect ruff's output and select only appropriate rules to launch with `--fix`.

**Sample**:

```yaml
# See https://pre-commit.com for more information
# See https://pre-commit.com/hooks.html for more hooks
repos:
- repo: https://github.com/pre-commit/pre-commit-hooks
  rev: v4.4.0
  hooks:
  -   id: trailing-whitespace
  -   id: end-of-file-fixer
- repo: https://github.com/psf/black
  rev: "23.3.0"
  hooks:
  -   id: black
- repo: https://github.com/astral-sh/ruff-pre-commit
  rev: v0.0.272
  hooks:
  - id: ruff
```

## `CHANGELOG.md`

Mandatory for a versioned project. Must follow [Keep A Changelog](https://keepachangelog.com/en/1.1.0/)'s format.
Ideally, entries in response to Github issues should mention name.

Sample:

```md
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- Dependency installation issue (#2)

## [0.1] - 2023-01-01

### Added

- Ability to do stuff
```

## `LICENSE`

Should be the _GNU General Public License v3.0_. We use the Github's license feature to add it (raw, complete, text).

Sample: [`GPL-3.0`](https://github.com/github/choosealicense.com/blob/gh-pages/_licenses/gpl-3.0.txt)

## `README.md`

README (markdown format) should at least contain (in this order):

- project name
- single line, general, description
- collection of badges:
  - [Codefactor](https://www.codefactor.io)
  - License
  - Code coverage via codecov.io
  - [PyPi](https://pypi.org)
  - Python Version
- Installation/usage instructions
- Contribution guidelines (or at least a link to [Contributing](https://github.com/openzim/overview/wiki/Contributing))

**Sample**:
   
```md
    # great-project
   
    Leverages great things to achieve great results
   
    [![CodeFactor](https://www.codefactor.io/repository/github/openzim/overview/badge)](https://www.codefactor.io/repository/github/openzim/overview)
    [![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
    [![codecov](https://codecov.io/gh/openzim/overview/branch/main/graph/badge.svg)](https://codecov.io/gh/openzim/overview)
    [![PyPI version shields.io](https://img.shields.io/pypi/v/great_project.svg)](https://pypi.org/project/great_project/)
    [![PyPI - Python Version](https://img.shields.io/pypi/pyversions/great_project.svg)](https://pypi.org/project/great_project)
   
    ## Usage
   
     ❯ great-project --help
     usage: great-project [-h] [-V]
    
     Something
   
    ### Installation
   
   You'd want to install it in a dedicated virtual-environment (`python3 -m venv some-env && source ./some-env/bin/activate`)
   
     
     ❯ pip install great-project
   
    ### Contributing
   
     ❯ pip install -e .
   
   Great-project adheres to openZIM's [Contribution Guidelines](https://github.com/openzim/overview/wiki/Contributing)
```

## `pyproject.toml`

Python setup uses `hatchling` as build backend and leans on [`hatch`](https://hatch.pypa.io) for various features.

### Target Python Version 

Target  depends on the audience of the project:
- Specific version if audience has specific requirement (eg. raspberry-pi)
- Latest stable version for internal tools (eg. docker deployed)
- [Latest still maintained version](https://en.wikipedia.org/wiki/History_of_Python#Table_of_versions) for larger audience (eg. library)

### Version

Version must be dynamic and set once in code. `module.__about__` usually.

### Dependencies

- Solely specified in this file.
- Projects that are not meant to interact with others (tools vs library) use strict matching versions.
- Libraries and alike uses ranges when possible (semantic versioning).

### Linting

- Black (latest available version)
- Ruff for import sorting (isort-like) and all other checks
- Dedicated hatch environment
- Black and ruff configuration so those works without hatch as well
- Scripts for just black and just ruff checking
- Scripts for black fixing and ruf fixing (accepts params)
- Scripts for global checking and fixing
- Sample ruff configuration

### QA

- Tests and coverage reporting with [`pytest`](https://docs.pytest.org)
- Dedicated hatch environment
- Hatch environment matrix to easily tests on multiple python versions
- pytest and coverage configuration so those works without hatch as well
- Scripts for running tests (accepts params), running with coverage and reporting

```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "great-project"
authors = [
  { name = "Kiwix", email = "dev@kiwix.org" },
]
keywords = ["some"]
requires-python = ">=3.10"
description = "A Great Project"
readme = "README.md"
license = {text = "GPL-3.0-or-later"}
classifiers = [
    "Programming Language :: Python :: 3",
    "Programming Language :: Python :: 3.11",
    "License :: OSI Approved :: GNU General Public License v3 or later (GPLv3+)",
]
dependencies = [
    "requests==2.31.0",
]
dynamic = ["version"]

[project.optional-dependencies]
scripts = [
  "invoke==2.1.2",
]
lint = [
  "black==23.3.0",
  "ruff==0.0.272",
]
test = [
  "pytest==7.3.1",
  "coverage==7.2.7",
]
dev = [
  "pre-commit==3.3.3",
  "great-project[scripts]",
  "great-project[lint]",
  "great-project[test]",
]

[project.urls]
Homepage = "https://github.com/openzim/great-project"
Donate = "https://www.kiwix.org/en/support-us/"

[project.scripts]
great-binary = "great_project:entrypoint"

[tool.hatch.version]
path = "src/great_project/__about__.py"

[tool.hatch.build]
exclude = [
  "/.github",
]

[tool.hatch.envs.test]
features = ["scripts", "test"]

[[tool.hatch.envs.test.matrix]]
python = ["3.10", "3.11"]

[tool.hatch.envs.test.scripts]
test = "inv test --args '{args}'"
test-cov = "inv test-cov --args '{args}'"
cov-report = "inv cov-report"
cov = "inv cov --args '{args}'"

[tool.hatch.envs.lint]
template = "lint"
skip-install = false
features = ["lint"]

[tool.hatch.envs.lint.scripts]
lint-black = "inv lint-black --args '{args}'"
lint-ruff = "inv lint-ruff --args '{args}'"
lintall = "inv lint --args '{args}'"
fix-black = "inv fix-black --args '{args}'"
fix-ruff = "inv fix-ruff --args '{args}'"
fixall = "inv fixall --args '{args}'"

[tool.black]
line-length = 88
target-version = ['py310']

[tool.ruff]
target-version = "py311"
line-length = 88
src = ["src"]
select = [
  "A",  # flake8-builtins
  # "ANN",  # flake8-annotations
  "ARG",  # flake8-unused-arguments
  # "ASYNC",  # flake8-async
  "B",  # flake8-bugbear
  # "BLE",  # flake8-blind-except
  "C4",  # flake8-comprehensions
  "C90",  # mccabe
  # "COM",  # flake8-commas
  # "D",  # pydocstyle
  # "DJ",  # flake8-django
  "DTZ",  # flake8-datetimez
  "E",  # pycodestyle (default)
  "EM",  # flake8-errmsg
  # "ERA",  # eradicate
  # "EXE",  # flake8-executable
  "F",  # Pyflakes (default)
  # "FA",  # flake8-future-annotations
  "FBT",  # flake8-boolean-trap
  # "FLY",  # flynt
  # "G",  # flake8-logging-format
  "I",  # isort
  "ICN",  # flake8-import-conventions
  # "INP",  # flake8-no-pep420
  # "INT",  # flake8-gettext
  "ISC",  # flake8-implicit-str-concat
  "N",  # pep8-naming
  # "NPY",  # NumPy-specific rules
  # "PD",  # pandas-vet
  # "PGH",  # pygrep-hooks
  # "PIE",  # flake8-pie
  # "PL",  # Pylint
  "PLC",  # Pylint: Convention
  "PLE",  # Pylint: Error
  "PLR",  # Pylint: Refactor
  "PLW",  # Pylint: Warning
  # "PT",  # flake8-pytest-style
  # "PTH",  # flake8-use-pathlib
  # "PYI",  # flake8-pyi
  "Q",  # flake8-quotes
  # "RET",  # flake8-return
  # "RSE",  # flake8-raise
  "RUF",  # Ruff-specific rules
  "S",  # flake8-bandit
  # "SIM",  # flake8-simplify
  # "SLF",  # flake8-self
  "T10",  # flake8-debugger
  "T20",  # flake8-print
  # "TCH",  # flake8-type-checking
  # "TD",  # flake8-todos
  "TID",  # flake8-tidy-imports
  # "TRY",  # tryceratops
  "UP",  # pyupgrade
  "W",  # pycodestyle
  "YTT",  # flake8-2020
]
ignore = [
  # Allow non-abstract empty methods in abstract base classes
  "B027",
  # Allow boolean positional values in function calls, like `dict.get(... True)`
  "FBT003",
  # Ignore checks for possible passwords
  "S105", "S106", "S107",
  # Ignore complexity
  "C901", "PLR0911", "PLR0912", "PLR0913", "PLR0915",
]
unfixable = [
  # Don't touch unused imports
  "F401",
]

[tool.ruff.isort]
known-first-party = ["great_project"]

[tool.ruff.flake8-tidy-imports]
ban-relative-imports = "all"

[tool.ruff.per-file-ignores]
# Tests can use magic values, assertions, and relative imports
"tests/**/*" = ["PLR2004", "S101", "TID252"]

[tool.pytest.ini_options]
minversion = "7.3"
testpaths = ["tests"]
pythonpath = [".", "src"]

[tool.coverage.paths]
great_project = ["src/great_project"]
tests = ["tests"]

[tool.coverage.run]
source_pkgs = ["great_project"]
branch = true
parallel = true
omit = [
  "src/great_project/__about__.py",
]

[tool.coverage.report]
exclude_lines = [
  "no cov",
  "if __name__ == .__main__.:",
  "if TYPE_CHECKING:",
]

```

## `src/package_name/__about__.py`

Contains `__version__` string at least.


## `tasks.py`

Commands for linting and QA.

**Sample**:

```py
from invoke import task


@task(optional=["args"], help={"args": "pytest additional arguments"})
def test(c, args: str = ""):
    """run tests (without coverage)"""
    c.run(f"pytest {args}")


@task(optional=["args"], help={"args": "pytest additional arguments"})
def test_cov(c, args: str = ""):
    """run test vith coverage"""
    c.run(f"coverage run -m pytest {args}")


@task()
def cov_report(c):
    """report coverage"""
    c.run("coverage combine", warn=True)
    c.run("coverage report --show-missing")


@task(optional=["args"], help={"args": "pytest additional arguments"})
def cov(c, args: str = ""):
    """run tests and report coverage"""
    test_cov(c, args)
    cov_report(c)


@task(
    optional=["args"], help={"args": "linting tools (black, ruff) additional arguments"}
)
def lint_black(c, args: str = "."):
    c.run("black --version")
    c.run(f"black --check --diff {args}")


@task(
    optional=["args"], help={"args": "linting tools (black, ruff) additional arguments"}
)
def lint_ruff(c, args: str = "."):
    c.run("ruff --version")
    c.run(f"ruff check {args}")


@task(
    optional=["args"], help={"args": "linting tools (black, ruff) additional arguments"}
)
def lintall(c, args: str = "."):
    """check linting"""
    lint_black(c, args)
    lint_ruff(c, args)


@task(optional=["args"], help={"args": "black additional arguments"})
def fix_black(c, args: str = "."):
    """fix black formatting"""
    c.run(f"black {args}")


@task(optional=["args"], help={"args": "ruff additional arguments"})
def fix_ruff(c, args: str = "."):
    """fix all ruff rules"""
    c.run(f"ruff --fix {args}")


@task(
    optional=["args"],
    help={"args": "linting (fix mode) tools (black, ruff) additional arguments"},
)
def fixall(c, args: str = "."):
    """fix everything automatically"""
    fix_black(c, args)
    fix_ruff(c, args)
    lintall(c, args)
```

# Usage

## Using Hatch

```sh
❯ pip install hatch

# local install (in default env) / re-sync packages
❯ hatch run pip list
❯ pre-commit install

# scripts discovery
❯ hatch env show

# linting, testing, coverage
❯ hatch run lint:lintall
❯ hatch run lint:fixall
# run tests on all matrixed' envs
❯ hatch run test:test
# run tests in a single matrixed' env
❯ hatch env run -e test -i py=3.11 cov

# building packages
❯ hatch build
```

## Bare Python

```sh
❯ python3 -m venv .env && source .env/bin/activate

# local install / install newly added packages
❯ pip install -e .[dev]
❯ pre-commit install

# scripts discovery
❯ inv -l

# linting, testing, coverage
❯ inv lintall
❯ inv fixall
❯ inv test
❯ inv cov

# building packages
❯ pip install build
❯ python3 -m build
```
