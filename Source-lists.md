# Source lists

`hyperdrive` performs sky-model calibration. Sky-model source lists describe
what the sky looks like, and the closer the sky model matches the data, the
better the calibration quality.

A sky-model source list is composed of many sources, and each source is composed
of at least one component. Within the code, a source list is a tree structure
associating a source name to a collection of components.

Source lists have historically been bespoke. In line with `hyperdrive`'s goals,
`hyperdrive` will read many source list formats, but also presents its own
preferred format (which is hopefully also suitable for other applications!).
Each supported format is detailed below. `hyperdrive` provides a means of
converting between formats.

## Component types

Each component in a sky model is represented in one of three ways:

* point source
* Gaussian
* shapelet

Point sources are the simplest. Gaussian sources could be considered the same as
point sources, but have details on their structure (major- and minor-axes,
position angle). Finally, shapelets are described the same way as Gaussians but
additionally have multiple "shapelet components". Examples of each of these
components can be found below and in the `examples` directory.

## Flux-density types

The flux density of a component in a sky model is represented in one of three
ways:

* power law
* curved power law
* list

Most astrophysical sources are modelled as power laws. These are simply
described by a reference Stokes I, Q, U and V flux density at a frequency
alongside a spectral index.

Curved power laws are formalised in Section 4.1 of [Callingham et al.
2017](https://ui.adsabs.harvard.edu/abs/2017ApJ...836..174C/abstract). These are
the same as power laws but with an additional "spectral curvature" parameter
`q`.

Both kinds of power law flux-density representations are preferred in
`hyperdrive`, however, the generic "list" type is also supported.

The list type is simply many instances of a Stokes I, Q, U and V value at a
frequency. The biggest problem with this type is that a power law has to be
assumed between every pair of list points, and this may not match reality well.
In addition, it is feared that the "jagged" shape of a source's spectral energy
distribution introduces artefacts into an EoR power spectrum. Finally, it is
relatively expensive to estimate flux densities from a list type. For all these
reasons, users are strongly encouraged to not use list types where possible.

`hyperdrive` is able to convert list types into power laws. It will attempt this
by default when calibrating, but not by default when converting source list
formats. The list to power law conversion procedure is as follows:

* Fit a power law to a list of flux densities via least squares
* Test the fitted power law at each of the list flux densities
* Is the difference significant? Break, don't use the fitted power law (use the
  original list)
* All differences insignificant? Replace the list with the fitted power law

At the time of writing, a "significant" difference is greater than 1%.

## Supported formats

### hyperdrive format

Coordinates are right ascension and declination, both with units of degrees in
the J2000 epoch. All frequencies are in Hz and all flux densities are in Jy.

All Gaussian and shapelet sizes are in arcsec, but their position angles are in
degrees.

`hyperdrive`-style source lists can be read from and written to either the
[YAML](https://yaml.org/) or [JSON](https://www.json.org/json-en.html) file
formats (YAML preferred). Example Python code to read and write these files is
in the `examples` directory.

As most sky-models only include Stokes I, Stokes Q, U and V are not required to
be specified. If they are not specified, they are assumed to have values of 0.

#### Example
<details>

The following are the contents of a valid YAML file. `super_sweet_source1` is a
single-component point source with a list-type flux density.
`super_sweet_source2` has two components: one Gaussian with a power law, and a
shapelet with a curved power law.

```yaml
---
super_sweet_source1:
  - ra: 10.0
    dec: -27.0
    comp_type: point
    flux_type:
      list:
        - freq: 180000000.0
          i: 10.0
        - freq: 170000000.0
          i: 5.0
          q: 1.0
          u: 2.0
          v: 3.0
super_sweet_source2:
  - ra: 0.0
    dec: -35.0
    comp_type:
      gaussian:
        maj: 20.0
        min: 10.0
        pa: 75.0
    flux_type:
      power_law:
        si: -0.8
        fd:
          freq: 170000000.0
          i: 5.0
          q: 1.0
          u: 2.0
          v: 3.0
  - ra: 155.0
    dec: -10.0
    comp_type:
      shapelet:
        maj: 20.0
        min: 10.0
        pa: 75.0
        coeffs:
          - n1: 0
            n2: 1
            value: 0.5
    flux_type:
      curved_power_law:
        si: -0.6
        fd:
          freq: 150000000.0
          i: 50.0
          q: 0.5
          u: 0.1
        q: 0.2
```

</details>

### André Offringa format (`ao`)

This format is used by `calibrate` within `mwa-reduce` (closed source code).

RA is in decimal hours (0 to 24) and Dec is in degrees in the J2000 epoch, but
sexagesimal formatted. All frequencies and flux densities have their units
annotated (although these appear to only be MHz and Jy, respectively).

Point and Gaussian components are supported, but not shapelets. All Gaussian
sizes are in arcsec, but their position angles are in degrees.

Flux densities must be specified in the power law or "list" style (i.e. curved
power laws are not supported).

Source names are allowed to have spaces inside them, because the names are
surrounded by quotes. This is fine for reading, but when converting one of these
sources to another format, the spaces need to be translated to underscores.

#### Example
<details>

    source {
      name "3C444"
      component {
        type point
        position -01h45m34.4s -17d01m30s
        measurement {
          frequency 167.355 MHz
          fluxdensity Jy 37.0557 0 0 37.0557
        }
        measurement {
          frequency 197.435 MHz
          fluxdensity Jy 32.5745 0 0 32.5745
        }
      }
      component {
        type gaussian
        position 11h49m01.062s -12d04m12.1809s
        shape 155.7 148.7 87.9
        measurement {
          frequency 157.355 MHz
          fluxdensity Jy 27.0557 0 0 37.0557
        }
        measurement {
          frequency 187.435 MHz
          fluxdensity Jy 22.5745 0 0 32.5745
        }
      }
    }

</details>

### RTS format (`rts`)

Coordinates are right ascension and declination, which have units of decimal
hours (i.e. 0 - 24) and degrees, respectively. All frequencies are in Hz, and
all flux densities are in Jy.

Gaussian and shapelet sizes are specified in arcminutes, whereas position angles
are in degrees. (TODO: Are position angles clockwise? Start from "straight up"?)

All flux densities are specified in the "list" style (i.e. power laws and curved
power laws are not supported).

Keywords like `SOURCE`, `COMPONENT`, `POINT` etc. must be at the start of a line
(i.e. no preceding space).

RTS sources always have a "base source", which can be thought of as a
non-optional component or the first component in a collection of components.

#### Example
<details>

Taken from [srclists](https://github.com/JLBLine/srclists), file
`srclist_pumav3_EoR0aegean_fixedEoR1pietro+ForA_phase1+2.txt`.

Simple single-component point source:

    SOURCE J161720+151943 16.2889374 15.32883
    FREQ 80.0e+6 1.45351 0 0 0
    FREQ 100.0e+6 1.23465 0 0 0
    FREQ 120.0e+6 1.07389 0 0 0
    FREQ 140.0e+6 0.95029 0 0 0
    FREQ 160.0e+6 0.85205 0 0 0
    FREQ 180.0e+6 0.77196 0 0 0
    FREQ 200.0e+6 0.70533 0 0 0
    FREQ 220.0e+6 0.64898 0 0 0
    FREQ 240.0e+6 0.60069 0 0 0
    ENDSOURCE

Two component Gaussian source:

    SOURCE EXT035221-3330 3.8722900 -33.51040
    FREQ 150.0e+6 0.34071 0 0 0
    FREQ 170.0e+6 0.30189 0 0 0
    FREQ 190.0e+6 0.27159 0 0 0
    FREQ 210.0e+6 0.24726 0 0 0
    GAUSSIAN 177.89089 1.419894937734689 0.9939397975299238
    COMPONENT 3.87266 -33.52005
    FREQ 150.0e+6 0.11400 0 0 0
    FREQ 170.0e+6 0.10101 0 0 0
    FREQ 190.0e+6 0.09087 0 0 0
    FREQ 210.0e+6 0.08273 0 0 0
    GAUSSIAN 2.17287 1.5198465761214996 0.9715267232520484
    ENDCOMPONENT
    ENDSOURCE

Single component shapelet source (truncated):

    SOURCE FornaxA 3.3992560 -37.27733
    FREQ 185.0e+6 209.81459 0 0 0
    SHAPELET2 68.70984356 3.75 4.0
    COEFF 0.0 0.0 0.099731291104
    COEFF 0.0 1.0 0.002170910745
    COEFF 0.0 2.0 0.078201040179
    COEFF 0.0 3.0 0.000766942939
    ENDSOURCE

</details>

## Conversion

`hyperdrive` can convert (as best it can) between different source list formats.
`hyperdrive srclist-convert` takes the path to input file, and the path to the
output file to be written. If it isn't specified, the type of the input file
will be guessed. Depending on the output file name, the output source list type
may need to be specified.

## Verification

`hyperdrive` can be given many source lists in order to test that they are
correctly read. For each input file, `hyperdrive srclist-verify` will print out
what kind of source list the file represents (i.e. `hyperdrive`, `ao`, `rts`,
...) as well as how many sources and components are within the file.
