This is a catalogue of known issues and solutions for converting notebooks to html with `Sphinx`
See [Sphinx documentation](https://nbsphinx.readthedocs.io/en/0.4.3/markdown-cells.html) for some guidelines around how markdown in notebooks converts to html.

## Bullets

### Bullets not displaying correctly

#### Check that there is an empty line before your bullet list
```
My list:

* one
* two
```

as opposed to
```
My list:
* one
* two
```

#### Check that you have used `*` to mark bullets, rather than `-`
```
My list:

* one
* two
```

as opposed to
```
My list:

- one
- two
```

#### Check that sub-lists are indented by four spaces, rather than two
```
My list:

* one
    * two
    * three
* four
```

as opposed to
```
My list:

* one
  * two
  * three
* four
```

## Text formatting
### Text displays strangely

Examples
* Products used: `ga_ls5t_ard_3 <https://explorer.sandbox.dea.ga.gov.au/ga_ls5t_ard_3>`__
* Notebook currently compatible with both the ``NCI`` and ``DEA Sandbox`` environments

Solution: check whether there are two kinds of formatting and reduce it to one.

Examples
* [ga_ls56_ard_3](https://explorer.sandbox.dea.ga.gov.au/ga_ls5t_ard_3) rather than [`ga_ls5_ard_3`](https://explorer.sandbox.dea.ga.gov.au/ga_ls5t_ard_3)
* **Compatible with NCI** rather than **Compatible with `NCI`**

### Disappearing headers
Some headers don't appear. No current known cause or solution.