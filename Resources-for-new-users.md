* [Style Guide](./Style-Guide)
* [The standard API for a type](./The-standard-API-for-a-type)

## Tactics and tricks
* `exact, apply, refine, use`
* `now, abstract`
* `pose, assert`
* `do n` (and `repeat`, of which the use is discouraged)
* (`intro` and `intros`).
* `Locate, Search`
* `Time`
* `Unset Printing Notations`, `Set Printing Coercions`, `Set Printing Implicit`.

## Tutorials on the following topics
(We can probably borrow some material from the cortona course)
* Category theory (displayed categories), univalence, (limits?)
* Working with `transportf`, and how to avoid it wherever possible. Lemmas like `transportf_set`, `transport_f_f`, `transpose_transportf`, `subtypePairEquality` (`subtypePath`), `idpath_transportf`, `transportf_const`, `functtransportf` and the applicability of custom lemmas.
* Not sure. But somewhere someone needs to mention that `setproperty` and `homset_property` can close a lot of goals.
* Introducing and eliminating paths, maybe? Like path induction, path inversion and composition, `total2_paths_f`, `base_paths`, `fiber_paths`, `maponpaths`, `split`
* (Weak) equivalences: `(is)weq_iso`, `invweq` and `invmap`, `homotweqinvweq`, `homotinvweqweq`, `weqcomp`, `isweqhomot`
...

## FAQ
* [My proof is slow](./My-proof-is-slow)

## List of relevant reading about Univalent mathematics / HoTT / topics related to the library
* Nlab
* Dan Grayson's introduction to univalent foundations?
* The HoTT book
* The paper about Displayed Categories