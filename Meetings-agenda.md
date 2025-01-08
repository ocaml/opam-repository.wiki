* Always start the meeting asking how’s everyone doing and if they have any issues
* Does anyone want to write the [meeting notes](https://github.com/ocaml/opam-repository/wiki/Meeting-notes) this week?
* Add any major changes (CI, new maintainers, …) to the [meeting notes](https://github.com/ocaml/opam-repository/wiki/Meeting-notes)

For the next meeting:

* discuss x-maintenance-intent syntax
  - Daniel requesting "maintain the latest version and the last version compatible with a given OCaml compiler version"
  - https://github.com/ocaml/opam/issues/6348#issuecomment-2576275385
  - https://github.com/ocaml/merlin/issues/1879#issuecomment-2577981321
* discuss the use of `flags: deprecated`
* call for more opam-repository maintainers?

Typical tasks:
* Are there been any change in the infrastructure? (opam-repo-ci, machines, Github Actions, …)
  * If so make sure they are noted in [ocaml/infrastructure](https://github.com/ocaml/infrastructure) and in the [README](https://github.com/ocaml/opam-repository/blob/master/README.md) (such as for a change in the tested platforms)
* Are there big issues to discuss first?
* Are there **upcoming surprises** that we should know about?
  * e.g any upcoming big PRs (dune, JaneStreet packages, Tezos, …)?
* Progress on the documentation for maintainers
* Progress on the documentation for publishers

On quiet weeks:
* revisit long standing issues and PRs, close them if deemed necessary.