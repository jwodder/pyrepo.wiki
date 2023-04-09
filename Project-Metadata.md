- Python projects should always have the following fields set:
    - `name`
    - `version`
        - This is either read from the `__version__` variable in the project's
          initfile or set via
          [`versioningit`](https://github.com/jwodder/versioningit)
        - Use [semantic versioning](http://semver.org)
            - Breaking changes pre-v1 should only happen on `v0.X.0` releases
    - `author`
    - `author_email`
    - `description`
    - `license`
    - `long_description` — Read from `README.rst`
    - `long_description_content_type` — Set to `text/x-rst`
    - `license_files` — Set to `LICENSE`
    - `url` — Set to the URL of the GitHub repository
    - `keywords` — These should be written out one per line in `setup.cfg` so
      that they end up being comma-separated in the final `METADATA` file
    - `classifiers`
        - Don't bother with "Development Status" classifiers
        - Include classifiers for all supported Python versions (up through the
          most recently released) and implementations
        - If the project is Python 3-only, include the `Programming Language ::
          Python :: 3 :: Only` classifier
        - Include a classifier for the license
        - If the project provides type annotations (i.e., has a `py.typed`
          file), include the `Typing :: Typed` classifier
    - `project_urls`
        - Include a "Source Code" entry pointing to the GitHub repository
        - Include a "Bug Tracker" entry pointing to the GitHub repository's
          issues page
        - If the project has a Read the Docs site, include a "Documentation"
          entry pointing to it
    - `python_requires` — Should be in the form `>=3.X`

- Development, testing, and documentation requirements should *not* be included
  in the project's `install_requires` or `extras_require`, as they are not
  relevant to consumers of the final built project.

- `install_requires` should be stored directly in `setup.cfg` and not read from
  a `requirements.txt` file.

- Do not use `setup_requires`; use `pyproject.toml` instead.

- Do not use `tests_require`; test dependencies belong in `tox.ini`.

    - Test dependencies (including linting & typing dependencies) should not
      have upper version bounds.

        - **Rationale**: When a new major version (or a new minor version, if
          still < 1.0) of a test dependency is released, adopting it will
          either break the testing setup or not.

            - If adopting the new version breaks the testing setup and we use
              upper version bounds, then the only inconvenience is to the
              developer who has to update both the testing setup and the
              version bound.

            - If adopting the new version breaks the testing setup and we
              *don't* use upper version bounds, then the only inconvenience is
              to (a) those who run the tests, which we can expect to be only
              the developers, and (b) the developer who has to update the
              testing setup.

            - If adopting the new version does not break the testing setup and
              we use upper version bounds, then the only inconvenience is to
              the developer who has to update the version bound.

            - If adopting the new version does not break the testing setup and
              we *don't* use upper version bounds, then no one is
              inconvenienced, and nothing needs to be done.

            Hence, because breaking changes in testing dependencies
            inconvenience only the developers and not the end-users, we are
            free to let the testing setup break immediately on new version
            releases, as doing so reduces the amount of upkeep by developers in
            the long run.

- Do not use `scripts`; use `console_scripts` entry points instead.

- Do not use `data_files`.
