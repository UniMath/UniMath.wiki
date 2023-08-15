## Style guide
(superset of [UniMath/README.md](https://github.com/UniMath/UniMath/blob/master/UniMath/README.md)):
* Add comments to your code
* avoid inductive types
* take care of opaqueness
* use notation wherever possible (and feasible), ...
* Make sure that all variables (from `induction` and `intros`) are introduced by name
* Naming of files, variables, (definitions, for example: "x_to_y" or "y_from_x"?)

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
* Working with `transportf`, and how to avoid it wherever possible. Lemmas like `transportf_set`, `transport_f_f`, `transpose_transportf`, `subtypePairEquality`, `idpath_transportf`, `transportf_const`, `functtransportf` and the applicability of custom lemmas.
* Not sure. But somewhere someone needs to mention that `setproperty` and `homset_property` can close a lot of goals.
* Introducing and eliminating paths, maybe? Like path induction, path inversion and composition, `total2_paths_f`, `base_paths`, `fiber_paths`, `maponpaths`
* (Weak) equivalences
...

## The default scheme for creating a new type and its API
```coq
(* The data of a foo is a bar, together with some additional information. *)
Definition foo_data = sum (b: bar) (x: datum1 b), datum2 b x.

Definition make_foo_data
  (b : bar)
  (x : datum1 b)
  (y : datum2 b x)
  : foo_data
  := b ,, x ,, y.

Coercion foo_data_to_bar (x : foo_data) : bar := pr1 x.
Definition foo_data_to_datum1 (x : foo_data) : datum1 x := pr12 x.
Definition foo_data_to_datum2 (x : foo_data) : datum2 x (foo_data_to_datum1 x) := pr22 x.

(* A foo has some properties *)
Definition is_foo (f : foo) :=
  (property1 f) x
  (property2 f).

Definition make_is_foo
  (f : foo) (* Maybe make this one implicit? *)
  (H1 : property1 f)
  (H2 : property2 f)
  : is_foo f
  := H1 ,, H2.
  
Definition foo :=
  sum (f : foo_data), is_foo f.

Definition make_foo
  (f : foo_data)
  (H : is_foo f)
  : foo
  := f ,, H.

Definition foo_to_foo_data (f : foo) : foo_data := pr1 f.

Definition foo_has_property1 (f : foo) : property1 f := pr12 f.
Definition foo_has_property2 (f : foo) : property2 f := pr22 f.

Lemma isaprop_is_foo (f : foo) (* or is_foo_isaprop? *)
  : isaprop (is_foo f).
Proof.
  apply isapropdirprod.
  ...
Qed.

Lemma foo_eq
  (f g : foo)
  (H1 : (f : bar) = (g : bar))
  (H2 : foo_data_to_datum1 f = foo_data_to_datum1 g)
  (H3 : foo_data_to_datum2 f = foo_data_to_datum2 g)
  : f = g.
Proof.
  apply subtypePairEquality'.
  ...
Qed.
```

## FAQ
* "Coq becomes extremely slow (and terms become very large) halfway through my proof" -> "Make sure that the irrelevant parts of your proofs are opaque."

## List of relevant reading about Univalent mathematics / HoTT / topics related to the library
* Nlab
* Dan Grayson's introduction to univalent foundations?
* The HoTT book
* The paper about Displayed Categories