# Make things opaque
One of the first things to check if proofs are becoming slow, or proof terms become large, is whether the things that should be opaque, are opaque.

# Try to pinpoint the origin of slowness
Sometimes, the problem is related to slow unification or normalization. If you finished the proof, but `Qed` takes ages, we want to find out which statement is the cause of this slowness. If you have not finished your proof yet, but it becomes increasingly slow, `Qed` will probably still be very slow when you are finished. To pinpoint the cause of the slowness, add the best Coq function ever:
```
Definition TODO { A : UU } : A.
Admitted.
```
Now add `apply TODO.` at the first line of the proof, and comment out the rest of the proof. See how long `Time Qed.` takes. Now, if `Time Qed.` is very fast, move the line with `TODO` down a bit. If it is slow, move `TODO` up. In this way, you can pinpoint where the slowness of `Qed` comes from.

Now, some pointers for speeding up your proof:
 * `exact` has more predictable unification behavior than `apply`.
 * Both `simpl` and `cbn` can lead to weird stuff with unification in the end. If something is slow, then they are the first candidates to look at.
 * `rewrite` is slower than `refine` and `exact`, because `rewrite` creates larger proof terms.

If the problem is caused by `simpl` or `cbn`. You can opt to remove those completely. This means that you probably cannot use `rewrite`, but instead, you must do the equational reasoning by hand.

To write the correct `refine` statements, here is a rough step-by-step guide:

Work in an `etrans`. This helps, because you have only one half of the goal to worry about.
Try to find the right place (where you wanted to do a rewrite) with `apply maponpaths` and `apply maponpaths_2`.