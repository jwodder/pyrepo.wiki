- Order in which imported modules should be listed:
    - standard modules
    - third-party modules
    - local modules
        - absolute imports
        - relative imports
            - `from . import ...` comes before `from .foo import ...`, which
              comes before `from .. import ...`, which comes before `from ..foo
              import`, which comes before `from ... import ...`, etc.
- Modules within a group are in alphabetical order, case insensitive
    - Double-underscores come before everything else
- Items imported from a module are in alphabetical order, case sensitive
- `import foo` and `from bar import ...` lines are not separated
- `import foo` comes before `from foo import bar`
- There should be no blank lines between `import` statements.
- All imports of non-submodules from a given module should appear in the same
  statement; i.e., do this:

        from foo import bar, baz

    Not this:

        from foo import bar
        from foo import baz

- Importing multiple modules in a single `import` statement is not allowed.
- Most of these requirements are enforced by the `jwodder` import style
  provided by
  [`flake8-import-order-jwodder`](https://pypi.org/project/flake8-import-order-jwodder/).
