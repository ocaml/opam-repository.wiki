## How do i test lower-bounds locally?

See https://github.com/ocaml/opam-repository/wiki/Lower-bound-check---DYI

## A package (subtly) breaks in version < N and version N is being released, what should i do?

Create a new draft PR to restrict the previous version and merge it after version N is merged. e.g. [#24243 (comment)](https://github.com/ocaml/opam-repository/pull/24243#issuecomment-1671908948)

## How to find lost archives of packages?

Archives of packages can be found from their checksum in alternative repository endpoints such as:
  * https://gitlab.ocamlpro.com/OCamlPro/opam-repository/-/tree/cached
  * https://opam.robur.coop
  * https://opam.ocaml.org

Simply go to these url at the path: `/cache/<name of checksum algorithm>/<first two characters of the hash>/<hash>`.
For example, `dune.1.0.0`'s archive has the following checksum: `md5=7435bc09a3967bf6da01e6cb7d37ccc3` so the archive is available at the following url:
- `https://opam.ocaml.org/cache/md5/74/7435bc09a3967bf6da01e6cb7d37ccc3`

If the original tarballs are available, we first ask the maintainers to replace their tarballs with the ones from the cache.
When this is not possible or they are reluctant, we upload them to the [opam-source-archives](https://github.com/ocaml/opam-source-archives) repository and update the opam files to point at the new location.

Note that if none of the known repositories have the archive you are looking for, the last resort could be [archive.softwareheritage.org](https://archive.softwareheritage.org/browse/search/?q=opam.ocaml.org%2Fpackages&with_visit=true&with_content=true&visit_type=opam). However note that the checksum will not be the same as with the original archive and thus should not be trusted at face value.

There is a (rough and preliminary) script for automating source repair at https://github.com/mseri/get_missing .


## What if a package I depend has been [archived](https://github.com/ocaml/opam-repository/blob/master/governance/policies/archiving.md)?

If your project is current and ongoing, it shouldn't depend on archived packages. If you need to resurrect an archived package, you have the following options:

1. adopt maintenance of the package version, and make a PR for the archived project you depend on to be unarchived (i.e., moved back to the main repo)
2. or convince the maintainer to put the effort into maintaining this specific version, and ask them to resurrect the package

## How can I prevent a package version I depend on from being [archived](https://github.com/ocaml/opam-repository/blob/master/governance/policies/archiving.md)?

There are two ways:

1. Volunteer to maintain the package version.
2. Publish any packages of yours that depend on the needed version to opam, and keep them maintained (we do not archive packages that are required for maintained packages to build correctly).

## How to install old OCaml compilers (< 4.11) that are no longer maintained in the opam-repository?

You must have `opam` installed. With the command
```
opam switch create 4.08.1 --repos default,archive=https://github.com/ocaml/ocaml-repository-archive.git
```
you create a fresh switch with OCaml 4.08.1 and the archive repository.

Each archival run is tagged, and the archival of packages incompatible with ocaml >= 4.11 is no different: the corresponding tag is `2026-05-before-lower-bound-ocaml411`.

Text adapted from the the corresponding [discuss post](https://discuss.ocaml.org/t/archival-ann-raising-the-ocaml-lower-bound-to-4-11-0-for-opam-repository/17965/14) by hannesm.
