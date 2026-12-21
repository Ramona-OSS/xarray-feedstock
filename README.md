About xarray-feedstock
======================

Feedstock license: [BSD-3-Clause](https://github.com/ramona-oss/xarray-feedstock/blob/main/LICENSE.txt)

Home: https://github.com/pydata/xarray

Package license: Apache-2.0

Summary: N-D labeled arrays and datasets in Python.

Current build status
====================


<table><tr>
    <td>All platforms:</td>
    <td>
      <a href="https://github.com/ramona-oss/xarray-feedstock/actions/workflows/conda-build.yml">
        <img src="https://github.com/ramona-oss/xarray-feedstock/actions/workflows/conda-build.yml/badge.svg?event=push&branch=main">
      </a>
    </td>
  </tr>
</table>

Current release info
====================

| Name | Downloads | Version | Platforms |
| --- | --- | --- | --- |
| [![Conda Recipe](https://img.shields.io/badge/recipe-xarray-green.svg)](https://anaconda.org/ramonaoptics/xarray) | [![Conda Downloads](https://img.shields.io/conda/dn/ramonaoptics/xarray.svg)](https://anaconda.org/ramonaoptics/xarray) | [![Conda Version](https://img.shields.io/conda/vn/ramonaoptics/xarray.svg)](https://anaconda.org/ramonaoptics/xarray) | [![Conda Platforms](https://img.shields.io/conda/pn/ramonaoptics/xarray.svg)](https://anaconda.org/ramonaoptics/xarray) |

Installing xarray
=================

Installing `xarray` from the `ramonaoptics` channel can be achieved by adding `ramonaoptics` to your channels with:

```
conda config --add channels ramonaoptics
conda config --set channel_priority strict
```

How to use
----------

<details>
<summary>With conda</summary>

```
conda install xarray
```

</details>

<details>
<summary>With mamba</summary>

```
mamba install xarray
```

</details>

<details>
<summary>With pixi</summary>

```
# for adding to your local project
pixi add xarray
# for installing globally
pixi global install xarray
```

</details>

Search package versions
-----------------------

It is possible to list all of the versions of `xarray` available on your platform:

<details>
<summary>With conda</summary>

```
conda search xarray --channel ramonaoptics
```

</details>

<details>
<summary>With mamba</summary>

```
mamba search xarray --channel ramonaoptics
```

</details>

<details>
<summary>With pixi</summary>

```
pixi search xarray --channel ramonaoptics
```

</details>

<details>
<summary>With mamba repoquery, which may provide more information</summary>

```
# Search all versions available on your platform:
mamba repoquery search xarray --channel ramonaoptics

# List packages depending on `xarray`:
mamba repoquery whoneeds xarray --channel ramonaoptics

# List dependencies of `xarray`:
mamba repoquery depends xarray --channel ramonaoptics
```

</details>




Updating xarray-feedstock
=========================

If you would like to improve the xarray recipe or build a new
package version, please fork this repository and submit a PR. Upon submission,
your changes will be run on the appropriate platforms to give the reviewer an
opportunity to confirm that the changes result in a successful build. Once
merged, the recipe will be re-built and uploaded automatically to the
`ramonaoptics` channel, whereupon the built conda packages will be available for
everybody to install and use from the `ramonaoptics` channel.
Note that all branches in the ramona-oss/xarray-feedstock are
immediately built and any created packages are uploaded, so PRs should be based
on branches in forks, and branches in the main repository should only be used to
build distinct package versions.

In order to produce a uniquely identifiable distribution:
 * If the version of a package **is not** being increased, please add or increase
   the [``build/number``](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#build-number-and-string).
 * If the version of a package **is** being increased, please remember to return
   the [``build/number``](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#build-number-and-string)
   back to 0.

Feedstock Maintainers
=====================

* [@TomNicholas](https://github.com/TomNicholas/)
* [@dcherian](https://github.com/dcherian/)
* [@jhamman](https://github.com/jhamman/)
* [@keewis](https://github.com/keewis/)
* [@kmuehlbauer](https://github.com/kmuehlbauer/)
* [@ocefpaf](https://github.com/ocefpaf/)
* [@shoyer](https://github.com/shoyer/)

