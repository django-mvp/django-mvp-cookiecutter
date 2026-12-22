### Fixed

- A package generated with browser tests no longer lists `pytest-playwright`
  in its dev group. The shared toolchain's test extra already requires it
  within a range, so Dependabot raised the looser direct entry past that range
  and its update failed as unsolvable.
