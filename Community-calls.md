This page holds (temporarily) the agenda and minutes of the bi-weekly community conference calls.

# January 11, 2022

## Agenda

- Welcome and introductions
  -  Briefly introduce yourself and where are you using (or planning to use) ReFrame?
- Development status
   - Team & contributions
     - Core team (@ekouts, @jgphpc, @rsarm, @teojgo, @vkarak, @victorusu)
     - Contributions are more than welcome!
   - Development model
     - Release train model: A new release every two weeks; releases are not delayed; whatever is ready and merged gets released
     - Semantic versioning: `<major>.<minor>.<patch>`
        - Patch-level bumps (every two weeks): bug fixes and new features (*no* deprecations)
        - Minor version bumps (every 6–8 weeks): introduction of major features (deprecations are allowed, but backward compatibility is ensured)
        - Major version bumps: backward compatibility may be broken.
   - Upcoming major features scheduled for [3.10](https://github.com/eth-cscs/reframe/projects/33).
      - Asynchronous builds (https://github.com/eth-cscs/reframe/pull/2194)
      - New test naming scheme (https://github.com/eth-cscs/reframe/pull/2355)
- Outlook for HPC Test library
   - Proof-of-concept in `hpctestlib/` (documentation: https://reframe-hpc.readthedocs.io/en/stable/hpctestlib.html)
   - Continue with creating library tests from our microbenchmarks
   - Still unclear: community contributions, library location (different repo?), moving to stable
- Discuss issues that need resolution (feature requests, bugs)
- Discuss interesting use cases