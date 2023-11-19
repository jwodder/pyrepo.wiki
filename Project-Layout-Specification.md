<!-- TODO:
* Describe .github/workflows/test.yml?
* Ban on requirements.txt files?
-->

- All text files must be encoded in UTF-8 and use Unix-style line endings.

- The project structure must be located at the top level/root of a Git
  repository.

- The project must consist of exactly one (1) top-level Python module (either a
  single `.py` file or a directory tree/package).

- The import name of the module must be the same as the project name *modulo*
  project name normalization.

- If the module is a single-file module, it must be located at the root of the
  project.

- If the module is a package, then the project must use a `src/` layout, in
  which the module (and only the module) is located inside a directory named
  "`src`".  In addition, the package and all recursive subpackages must contain
  `__init__.py` files.

    - Directories of package data should not contain `__init__.py` files.

- **Definition**: The project's *initfile* is the `__init__.py` file in the
  top-level package if the module is a package, or the module file itself if
  the module is a single-file module.

- The initfile must contain the following contents:

    - A docstring in which:
        - The first paragraph equals the package's short description/summary
        - The last paragraph instructs the reader to consult the project's
          GitHub repository and (if it exists) Read the Docs site for more
          information
        - The intervening paragraphs equal the introduction from the README
          (possibly with some formatting changes)

    - Assignments of literal strings to the following variables:
        - `__version__` — This is the primary source for the project's version
          number
            - Alternatively, the project may use
              [`versioningit`](https://github.com/jwodder/versioningit), in
              which case `__version__` should be set to
              `importlib.metadata.version(PROJECT_NAME)`, with provisions for
              supporting pre-3.8 Pythons if necessary.
        - `__author__` — Must be equal to the project's `author` field
        - `__author_email__` — Must be equal to the project's `author_email`
          field
        - `__license__` — Must be equal to the project's `license` field
        - `__url__` — Must be equal to the project's `url` field

    - If the module is a package serving as a library with a public API (as
      opposed to a command-line program), the public objects should be imported
      from their submodules here and then be listed in `__all__`.

- The project must have a `pyproject.toml` file containing a `[build-system]`
  section.

- The project must use Hatch to build.

- All metadata and project configuration values should be located in
  `pyproject.toml`.

- When not using `versioningit`, Hatch should be configured to extract the
  project's version from the `__version__` variable in the initfile.

- As soon as any nontrivial changes have been made after the first release, the
  project must include a `CHANGELOG.md` or `CHANGELOG.rst` file [in this
  format](https://github.com/jwodder/pyrepo/wiki/CHANGELOG-Format) listing said
  changes.
    - The section body for the initial release should just read "Initial
      release".
    - The changelog must not exist until after the first release.

- The following files (when they exist) must be included in the project's
  source distributions but not in its wheels:
    - `CHANGELOG.*`
    - `CONTRIBUTORS.*`
    - Test files (`test/`, `tox.ini`)
    - Sphinx documentation files (`docs/`)
    - `pyproject.toml`
    - `README.rst`

- The following files must not be included in either sdists or wheels:
    - anything not in version control in the first place
    - continuous integration configuration files (`.travis.yml`,
      `appveyor.yml`, etc.)
    - `.github/`
    - `.gitignore`
    - `*.pyc` files
    - `TODO.md`
    - `.readthedocs.yaml`
    - `.pre-commit-config.yaml`

- The project must have a `LICENSE` file containing the license for the code.
  This file must contain a line of the form "`Copyright (c) YEARS AUTHOR`"
  in which `YEARS` is a comma-, hyphen-, and/or space-delimited set of years in
  which the project was worked on.
    - The set of years should include all years in which a commit was made to
      the repository.
    - When code has been contributed to a project by a number of authors who
      are not the primary developer(s), the `AUTHOR` portion of the copyright
      line should end with "and contributors".

- The `LICENSE` file must be included in both sdists and wheels; in the latter
  case, it should be placed inside the `*.dist-info` directory.

- The project must contain a `README.rst` file [in this
  format](https://github.com/jwodder/pyrepo/wiki/README-Format) with the
  following contents, in order:
    - The following badges, when applicable:
        - repostatus badge — This should be "WIP" prior to the project's
          initial release and "Active" afterwards
        - A CI build status badge for the default branch
        - A Codecov.io coverage status badge
        - A shields.io badge listing supported Python versions (only once a
          PyPI release has been made)
        - A shields.io badge showing the project license
    - The following header links, when applicable:
        - GitHub — links to the project's GitHub repository
        - PyPI — links to the project's PyPI page
        - Documentation — links to the project's Read the Docs site
        - Issues — links to the GitHub repository's Issues page
        - Changelog — links to the changelog file in the GitHub repository
    - an introduction to the project
    - an "Installation" section that shows the basic `pip` command to run to
      install the project from PyPI (or from the GitHub repository, if not yet
      on PyPI)
        - Any extras the project declares should be listed & described here as
          well
        - The project's minimum supported Python version should be listed here
          as well
        - List any required external non-Python libraries here
        - The section should _not_ include instructions for installing directly
          from source, because if you can't figure that out on your own, you
          shouldn't be doing it.
    - an "Examples" section (optional)
    - any further sections

- The project must have a `.pre-commit-config.yaml` file enabling basic
  pre-commit hooks, including hooks for black, isort, and the same set of
  linters as used in `tox.ini`


Test Files
----------

- If the project has any tests, they must be located in files with names of the
  form `test_*.py` which are in turn placed in a `test/` directory.

- The `test/` directory must not contain an `__init__.py` file.

- Any test data is to be stored in `test/data/`.

- Tests are to be run under pytest via tox, with all test configuration
  (including test dependencies) placed in `tox.ini`.

- In `tox.ini`'s `[tox]` section, `envlist` should contain environments for all
  supported Python versions, and `skip_missing_interpreters` should be set to
  `True`.

- `tox.ini` should declare separate testenvs for linting and (when applicable)
  type-checking.

- Test dependencies (including linting & typing dependencies) should not have
  upper version bounds.

    - **Rationale**: When a new major version (or a new minor version, if still
      < 1.0) of a test dependency is released, adopting it will either break
      the testing setup or not.

        - If adopting the new version breaks the testing setup and we use upper
          version bounds, then the only inconvenience is to the developer who
          has to update both the testing setup and the version bound.

        - If adopting the new version breaks the testing setup and we *don't*
          use upper version bounds, then the only inconvenience is to (a) those
          who run the tests, which we can expect to be only the developers, and
          (b) the developer who has to update the testing setup.

        - If adopting the new version does not break the testing setup and we
          use upper version bounds, then the only inconvenience is to the
          developer who has to update the version bound.

        - If adopting the new version does not break the testing setup and we
          *don't* use upper version bounds, then no one is inconvenienced, and
          nothing needs to be done.

        Hence, because breaking changes in testing dependencies inconvenience
        only the developers and not the end-users, we are free to let the
        testing setup break immediately on new version releases, as doing so
        reduces the amount of upkeep by developers in the long run.


Sphinx Documentation Files
--------------------------

- If the project has any Sphinx documentation files, they must be located in a
  `docs/` directory.

- The `docs/` directory must not contain an `__init__.py` file.

- The `docs/` directory should contain a `requirements.txt` file listing
  documentation requirements, for use by both `tox.ini` and Read the Docs.

- `tox.ini` should contain a test environment that builds an HTML site from the
  Sphinx documentation.

- `docs/conf.py` should contain a `copyright` variable to which is assigned a
  string of the form "`YEARS AUTHOR`" in which `YEARS` is a comma-, hyphen-,
  and/or space-delimited set of years in which the project was worked on.
    - `YEARS` and `AUTHOR` must follow the same rules as in the copyright line
      of the `LICENSE` file; see above.

- The contents of the main page of the Sphinx documentation should be as
  follows:
    - A `.. module::` directive naming the module
    - A header of the form "PROJECT NAME — SHORT DESCRIPTION" with equally-long
      lines of equals signs above & below
    - The same set of header links as from `README.rst`, but with the Changelog
      link (if any) pointing to the changelog in the Read the Docs site
    - A `.. toctree::` with the `hidden` option, listing the other pages of the
      documentation (`changelog` last)
    - The introduction and subsequent sections from the README, possibly with
      formatting changes
    - Links to indices and tables

- When `CHANGELOG.*` exists, the Sphinx documentation should include a
  `changelog.rst` file with the same contents (*modulo* formatting changes)
  preceded by a `.. currentmodule::` directive (if necessary) and a
  `Changelog\n=========` header.

- Building Sphinx documentation should involve first installing the project in
  the build environment so that Sphinx can access the module.

- When the documentation is hosted on Read the Docs, the project must include a
  `.readthedocs.yaml` file.
