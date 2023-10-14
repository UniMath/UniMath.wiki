When one works with coq, there are many tactics that one learns to wield. Here is a list of some useful tactics:

### The "apply this proof term" tactics
There are four tactics that have similar purposes: `exact`, `apply`, `refine` and `use`. You give these a proof term, and they will try to match that term to the goal.

| | Does not allow for holes | Allows for holes |
|---|---|---|
|Needs the entire proof term | `exact` | `refine` |
|Does not need the entire proof term | `apply` | `use` |

Two of them need the entire proof term, whereas the two others don't. For example, with a hypothesis like `H1 : forall x : unit, x = tt` and a goal `y = tt`, one can `apply H1`, but not `exact H1`. The latter should be `exact (H1 y)` or `exact (H1 _)`. The other difference is that two of the tactics allow one to give holes that need to be filled in later, whereas the others don't. If we have a hypothesis `f: A -> B -> C`, `g: A -> B` and `a: A`, and we have a goal `C`, we can
```
refine (f (g _) _);
exact a.
```
or
```
use (f (g _));
exact a.
```
but not
```
apply (f (g _) _);
exact a.
```
One common application of `refine` is to be a more controllable rewrite. Like
```
refine (maponpaths (fun x => _ (_ x) _) (H1 _ p) @ ).
```
Will replace the left hand side of the equality `H1 _ p` with the right hand side, in some part (specified by the `_ (_ x) _`) of the left hand side of the goal.

### TODO
now, abstract
pose, assert
do n (and repeat, of which the use is discouraged)
(intro and intros).
Locate, Search
Time
Unset Printing Notations, Set Printing Coercions, Set Printing Implicit.