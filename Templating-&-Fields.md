ESIgen templates are written using [**Markdown**](https://daringfireball.net/projects/markdown/syntax) (a subset of HTML designed to be highly readable) syntax on top of the wonderful [**Jinja2**](http://jinja.pocoo.org/) engine (very powerful, but here we only useit to replace keywords with actual values). A quick preview on how a ESIgen template looks like can be found in [this folder](https://github.com/insilichem/esigen/tree/master/esigen/templates/reports). They can be very simple (as `simple.md`) or highly complex (as `default.md`).

As you see, you just write normal Markdown (syntax is described [here](https://github.com/tchapi/markdown-cheatsheet)) and then insert the desired variables between double curly braces, like this `{{ energy }}`. Jinja2 also supports `for` loops, `if` conditionals and so on, but you won't probably need it.

The available keywords are listed in the `cclib` documentation, in the [Parsed data](http://cclib.github.io/data.html) section. Make sure to only use unidimensional variables; ie, single numbers (`integer` or `float` in the *Data type* column).

Additionally, we provide these extra fields:
- `{{ viewer3d }}`: Insert interactive 3D depiction of the structure. Only available in web UI.
- `{{ image }}`: Static depiction of the structure. Requires PyMol.