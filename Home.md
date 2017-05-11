# Rationale

This repository is the public official fork of [cta-observatory/ctapipe](https://github.com/cta-observatory/ctapipe). It provides:

* on-going developments that may lead to pull-requests to `cta-observatory/ctapipe`
* changes that are only useful by LAPP users and thus are not meant to be integrated in `cta-observatory/ctapipe`.
* a git branch named `lapp` providing the latest official tag of cta-observatory/ctapipe, plus LAPP pull-requests not yet merged, and LAPP internal changes.
* a [`Dockerfile`](https://github.com/cta-lapp/ctapipe/blob/lapp/Dockerfile) to build the [`ctalapp/ctapipe`](https://hub.docker.com/r/ctalapp/ctapipe/) Docker image.

# Branching model

* the `master` branch is the master branch of `cta-observatory/ctapipe`. It contains nothing else.
* the `lapp` branch provides the LAPP version of ctapipe

# Main operations

## `master` branch synchronization

The `master` branch must be kept in sync with `cta-observatory/ctapipe`'s.:
   
    git remote -v | grep -q '^upstream' || git remote add upstream https://github.com/cta-observatory/ctapipe

    git fetch upstream
    git checkout master
    git merge upstream/master
    git push origin

For more information, please refer to [GitHub documentation](https://help.github.com/articles/syncing-a-fork/)

## `lapp` branch synchronization
* When a new tag is created on `cta-observatory/ctapipe`, the `lapp` branch synced to this tag:
    ```
    # retrieve the new tag
    git fetch upstream

    # switch to the destination branch
    git checkout lapp

    # merge up to the tag
    git merge <new_tag>

    # push the change on GitHub
    git push origin lapp
    ```
## Contributiopns to `cta-observatory/ctapipe`

Changes that are intended to be integrated back to `cta-observatory/ctapipe` may be developed in a dedicated branch created from `master`. Once developments are done, you can:
  1. Submit the changes to `cta-observatory/ctapipe` with a pull-request
  1. Merge the branch in `lapp`'s to to use it before the pull-request has been accepted and the code distributed in the next `cta-observatory/ctapipe` release.

Once the pull-request has been merged, the branch can be deleted.

Note: it is very important that the dedicated branch is created from `master`'s. Otherwise, if created from `lapp`'s, it will contain additional changes not meant to be merged to `cta-observatory/ctapipe`. It is also very important that the `master` branch is synced with `cta-observatory/master` before creating the dedicated branch to reduce the risk of conflicts when creating the pull-request afterward.

## Changes for CTA LAPP only

Other changes may be merged on the `lapp` branch. Of course you are free to use disposable branches to isolate your developments.