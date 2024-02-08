## UniMath

## The satellite repositories

The four satellites that fall within the continuous integration of this GitHub repository ([SetHITs](https://github.com/UniMath/SetHITs), [GrpdHITs](https://github.com/UniMath/GrpdHITs), [TypeTheory](https://github.com/UniMath/TypeTheory), [largecatmodules](https://github.com/UniMath/largecatmodules)) are less integrated parts of UniMath, just like the "contributions" that Coq had a long time ago. Satellites do not need to conform to the coding style of UniMath as consistently as the UniMath library itself (HITs use more inductive types). They are maintained, even if this often only means propagating upstream changes.

To download and compile a satellite repository, for example `SetHITs`, go to the root directory of the UniMath repository (so you should see a `UniMath` directory as well as a `README.md` file) and run
```bash
git clone git@github.com:UniMath/SetHITs.git
dune build SetHITs
```
You can also compile all of UniMath together with the satellites, by cloning the 4 repositories and running the compilation command:
```bash
git clone git@github.com:UniMath/SetHITs.git
git clone git@github.com:UniMath/GrpdHITs.git
git clone git@github.com:UniMath/TypeTheory.git
git clone git@github.com:UniMath/largecatmodules.git
dune build
```
Note that changes to the satellites have to be filed to their respective repositories, so you should fork the satellite repository that you are working on, make sure that your local copy has its origin set to that fork, and push to that fork. When you are done, create a pull request to the satellite repository.