# blood-numerics

## Tests

Test in release mode, and give everything to one command:

```sh
blood check
blood test --release                 # the whole workspace
blood test --release stats_dist_check  # one package, while you work on it
```

- `blood test` alone means `--dev`, which does not optimise. The tests here are mostly arithmetic, so that is several times slower. `--release` keeps the overflow checks.
- Do not loop over the packages. One `blood test` runs them side by side and shares what it builds.
- The first run in a new checkout builds everything and takes a minute or two. Later runs reuse the build.
