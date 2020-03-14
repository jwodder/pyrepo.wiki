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
- `import foo` comes before `from foo import bar`
