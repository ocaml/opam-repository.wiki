* **Q**: how do i test lower-bounds locally?
  * **A**: https://github.com/ocaml/opam-repository/pull/24159#issuecomment-1652121791
* **Q**: a package (subtilly) breaks in version < N and version N is being released, what should i do?
  * **A**: create a new draft PR to restrict the previous version and merge it after version N is merged.
    e.g. https://github.com/ocaml/opam-repository/pull/24243#issuecomment-1671908948 
* **Q**: How to find lost archives of packages?
  * **A**: https://archive.softwareheritage.org/browse/search/?q=opam.ocaml.org%2Fpackages&with_visit=true&with_content=true&visit_type=opam
  * **A**: https://gitlab.ocamlpro.com/OCamlPro/opam-repository/-/tree/cached/cache