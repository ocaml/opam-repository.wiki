* Always start the meeting asking how’s everyone doing and if they have any issues
* Does anyone want to write the [meeting notes](https://github.com/ocaml/opam-repository/wiki/Meeting-notes) this week?
* Add any major changes (CI, new maintainers, …) to the [meeting notes](https://github.com/ocaml/opam-repository/wiki/Meeting-notes)

For the next meeting:

* What to do with `afl-persistant` that is now broken on mac
```
+ /Users/mac1000/.opam/opam-init/hooks/sandbox.sh "build" "dune" "build" "-p" "afl-persistent" "-j" "11" (CWD=/Users/mac1000/.opam/4.14.1/.opam-switch/build/afl-persistent.1.4)
Processing  4/10: [afl-persistent: ./config.sh]
+ /Users/mac1000/.opam/opam-init/hooks/sandbox.sh "build" "./config.sh" (CWD=/Users/mac1000/.opam/4.14.1/.opam-switch/build/afl-persistent.1.4)
- ./config.sh: line 17: cannot create temp file for here document: Operation not permitted
[ERROR] The compilation of afl-persistent.1.4 failed at "./config.sh".
```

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