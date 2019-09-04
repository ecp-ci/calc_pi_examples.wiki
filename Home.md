There are two examples of how to build and execute the calc_pi examples using ECP gitlab-ci.  ECP gitlab-ci refers to the OnyxPoint enhanced gitlab version that contains many security and feature improvements which allow ECP users to run gitlab-ci across multiple laboratory resources safely.

The NMC example:

There is a file (nmc-p9-batch-gitlab-ci.yml): gitlab-ci.yaml was created specifically for the NMC P9 batch runner based in the existing .travis.yaml file.  The travis ci job appears to be created for an ubuntu based x86_64 system.

The NERSC example:

There is a file (calc_pi_NERSC_Cori.yml): was created specifically for the NERSC Cori platform batch runner based in the existing .travis.yaml file.  The travis ci job appears to be created for an ubuntu based x86_64 system.
