This page holds (temporarily) the agenda and minutes of the bi-weekly community conference calls.

# February 8, 2022

## Agenda

- Development updates
  - ReFrame 3.10.0 is out: https://github.com/eth-cscs/reframe/releases/tag/v3.10.0
  - ReFrame 3.10.1 planned for today: https://github.com/eth-cscs/reframe/milestone/74?closed=1
  - Next sprint: https://github.com/eth-cscs/reframe/milestone/75
  - Added new labels to tag each issue with the framework part it refers to
  - We plan to migrate the repo under `github.com/reframe-hpc`.
- Community feedback on use cases
  - Do you use or plan to use ReFrame to test and deploy software stack, e.g., using Spack/EasyBuild?
  - Towards relaxing `valid_systems` and `valid_prog_environs`: https://github.com/eth-cscs/reframe/issues/1987
  - Submit single node job automatically on every node of a reframe partition: https://github.com/eth-cscs/reframe/issues/2334
- Maintenance of scheduler backends
- AOB


# January 11, 2022

## Agenda

- Welcome and introductions
  -  Briefly introduce yourself and where are you using (or planning to use) ReFrame?
- Development status
   - Team & contributions
     - Core team (@ekouts, @rsarm, @teojgo, @vkarak, @victorusu)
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