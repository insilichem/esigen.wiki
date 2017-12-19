# Syntax
ESIgen templates are written using [**Markdown**](https://daringfireball.net/projects/markdown/syntax) (a subset of HTML designed to be highly readable) syntax on top of the wonderful [**Jinja2**](http://jinja.pocoo.org/) engine (very powerful, but here we only useit to replace keywords with actual values). A quick preview on how a ESIgen template looks like can be found in [this folder](https://github.com/insilichem/esigen/tree/master/esigen/templates/reports). They can be very simple (as `simple.md`, below) or highly complex (as `default.md`).

```
# {{name}}

- Stoichiometry: {{stoichiometry}}
- Electronic Energy (eV): {{electronic_energy}}
- Sum of electronic and thermal Enthalpies (eV): {{enthalpy}}
- Sum of electronic and thermal Free Energies (eV): {{free_energy}}
```

As you see, you just write normal Markdown (syntax is described [here](https://github.com/tchapi/markdown-cheatsheet)) and then insert the desired variables between double curly braces, like this `{{ energy }}`. Jinja2 also supports `for` loops, `if` conditionals and so on, but you won't probably need it. You can probably benefit from the [filters](http://jinja.pocoo.org/docs/2.10/templates/#filters), though, to post-process the values (ie, centering with respect to a fixed width with `{{ value|center(20) }}`)

# Fields

In the future, we will include all available keywords are listed in the `cclib` documentation, in the [Parsed data](http://cclib.github.io/data.html) section. Make sure to only use unidimensional variables; ie, single numbers (`integer` or `float` in the *Data type* column). For now,  these are the ones we support:

## Features

- `{{ name }}`. Extracted from the filename, without the extension.
- `{{ stoichiometry }}`
- `{{ alphaelectrons }}`.
- `{{ betaelectrons }}`
- `{{ basis_functions }}`
- `{{ imaginary_frequencies }}`
- `{{ mean_of_electrons }}`

## Magnitudes

- `{{ electronic_energy }}`
- `{{ enthalpy }}`
- `{{ free_energy }}`
- `{{ thermal_energy }}`
- `{{ zeropoint_energy }}`

If a field does not appear in the provided file, but it's requested in the template, its value will be reported as `N/A`.

## Structural info

- `{{ viewer3d }}`: Insert interactive 3D depiction of the structure. Only available in web UI.
- `{{ image }}`: Static depiction of the structure. Requires PyMol.
- `{{ cartesians }}`: Molecule structure exported in XYZ format.