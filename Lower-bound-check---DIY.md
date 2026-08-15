We build and test the package using the oldest possible versions of its dependencies, as determined by the opam solver, and limited by the explicit constraints in the opam file. This ensures that packages are declaring their actual bounds, and prevents users from installing package sets that can't work together.

## Testing lower bounds locally

The best we know how to do properly at the moment without taking too much time is to do it step by step (same as our CI does currently).

Using opam >= 2.2, run

```
opam install --solver=builtin-0install "--criteria=+count[version-lag,solution]" .
```

in a fresh local switch at the root of the project you want to test (or replacing `.` with your package name).

## Lower bounds checks in our CI

You may also want to incorporate this into your CI, as shown in [modern-ocaml](https://github.com/Khady/modern-ocaml/blob/main/.github/workflows/build-test.yml#L41) example project.

## References

Discussed in https://github.com/ocaml/opam-repository/pull/19149