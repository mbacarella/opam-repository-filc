# opam-repository-filc

An opam overlay for OCaml on [Fil-C](https://fil-c.org): the compiler package
and the shims needed to get popular libraries building.

Add it in front of the default opam repository. It only overrides what it has
to; everything else comes from the default repository unchanged.

## Use

Install a Fil-C release that includes OCaml (for example in `/opt/fil`), and
put it first in `PATH`:

    export PATH=/opt/fil/bin:$PATH

Install opam as usual, then create a switch:

    opam switch create filc \
      --repos filc=git+https://github.com/mbacarella/opam-repository-filc,default \
      'ocaml-system.5.5.2+filc'
    eval $(opam env --switch=filc)

After that, `opam install` works as usual. Keep the Fil-C OCaml on `PATH`
whenever you use the switch: the compiler lives outside of opam.

## What is here

- `ocaml-system.5.5.2+filc`: uses the OCaml found on `PATH`, after checking
  that it is 5.5.2 and built with Fil-C. It also tells `ocamlrun` where the
  switch keeps stub libraries.
- Patched versions of `dune`, `lwt` and `base`, each with its patches in
  `files/`. The compiler package conflicts with every other version of these
  three, so only the patched ones can be chosen.

## Policy

The patches here sit on top of official releases and do not wait for upstream
to accept them. When a patched package has a new release, the patches are
ported to it and the compiler package is moved to that version.

## Limits

- The Fil-C OCaml must include the compiler libraries and `.opt` tools
  (`compiler-libs/*.cmxa`, `ocamlc.opt`): `base`, `ppxlib` and `ocamlbuild`
  need them.
- Code built with Fil-C can only link against C libraries that were also built
  with Fil-C. A package that binds a system C library builds only if the Fil-C
  installation provides that library.
