# Syntax
ESIgen templates are written using [**Markdown**](https://daringfireball.net/projects/markdown/syntax) (a subset of HTML designed to be highly readable) syntax on top of the wonderful [**Jinja2**](http://jinja.pocoo.org/) engine, which allows easy keyword replacing. A quick preview on how a ESIgen template looks like can be found in [this folder](https://github.com/insilichem/esigen/tree/master/esigen/templates/reports). They can be very simple (as `simple.md`, below) or highly complex (as `default.md`).

```
# {{name}}

- Stoichiometry: {{stoichiometry}}
- Electronic Energy (eV): {{electronic_energy}}
- Sum of electronic and thermal Enthalpies (eV): {{enthalpy}}
- Sum of electronic and thermal Free Energies (eV): {{free_energy}}
```

As you see, you just write normal Markdown (syntax is described [here](https://github.com/tchapi/markdown-cheatsheet)) and then insert the desired variables between double curly braces, like this `{{ energy }}`. Jinja2 also supports `for` loops, `if` conditionals and so on, but you won't probably need it. However, one of the advanced features might be helpful: [filters](http://jinja.pocoo.org/docs/2.10/templates/#filters), which allow you to post-process some values (ie, centering with respect to a fixed width with `{{ value|center(20) }}`)

# Fields

## Features

- `{{ name }}`: Extracted from the filename, without the extension.
- `{{ stoichiometry }}`.
- `{{ alphaelectrons }}`.
- `{{ betaelectrons }}`.
- `{{ basis_functions }}`: Number of basis functions.
- `{{ imaginary_frequencies }}`: Negative frequencies.
- `{{ mean_of_electrons }}`: Mean of alpha and beta electrons.

## Magnitudes

- `{{ electronic_energy }}`.
- `{{ enthalpy }}`: Sum of electronic and thermal enthalpies, eV
- `{{ free_energy }}`: Sum of electronic and free energies, eV.
- `{{ thermal_energy }}`: Sum of electronic and thermal energies, eV.
- `{{ zeropoint_energy }}`: Sum of electronic and zero-point energies, eV.

If a field does not appear in the provided file, but it's requested in the template, its value will be reported as `N/A`.

## Structural info

- `{{ viewer3d }}`: Insert interactive 3D depiction of the structure. Only available in web UI.
- `{{ image }}`: Static depiction of the structure. Requires PyMol (not available on public demo!)
- `{{ cartesians }}`: Molecule structure exported in XYZ format.