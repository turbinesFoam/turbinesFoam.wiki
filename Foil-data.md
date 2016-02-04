Actuator line models rely on accurate foil section coefficient data. 


## Formatting

There are some sample foil data files included in `tutorials/resources/foilData`. These are formatted in OpenFOAM's style as a list of four element lists, i.e. `({alpha_deg} {cl} {cd} {cm})`. Note that the moment coefficient `{cm}` can be omitted and will be read as zero.

Foil data in other tabular formats can be reformatted using [foamPy](https://github.com/petebachant/foamPy). For example, if you have an NREL AeroDyn formatted file named `NACA0012.dat`, you can reformat the first "block" of data with 

```bash
foampy-reformat-foildata NACA0012.dat NACA0012_new
```

If you'd like reformat data that starts at a specific line, e.g. line 172, you can run

```bash
foampy-reformat-foildata NACA0012.dat NACA0012_new 172
```

You can also include an end line, though this is detected automatically as the first line without a row of numbers:

```bash
foampy-reformat-foildata NACA0012.dat NACA0012_new 172 185
```