Julia environments are finicky, and beyond the scope of this Wiki. 

## Julia is picky about how environments are passed to workers

```
julia --project=julia16 -p 4
```
should start with the project installed in `julia16` and 4 worker processes. In fact, the worker processes ignore the project packages, and the whole thing fails (see [this link](https://github.com/JuliaLang/julia/issues/28781)).

Workaround:

```
export JULIA_PROJECT=julia16
julia -p 4
```
seems to work.