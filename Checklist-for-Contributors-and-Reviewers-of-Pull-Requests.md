The following is a guide to be used for contributors and reviewers of `jwql` project pull requests.  Note that this document is only a guide; it should not be treated as fully comprehensive, foolproof list that must be used in all situations.  Remember: _a foolish consistency is the hobgoblin of little minds!_

If the contributor and reviewer can answer "yes" to all of the following questions, then conceivably the proposed changes are acceptable and the PR can be merged.

## Checklist of Contributors

#### Pertaining to the code:
- Does the code conform to the [`pyql` Style Guide](https://github.com/spacetelescope/jwql/blob/master/style_guide/style_guide.md)?
- Is any of the code functionality already available via native or third-party python libraries?
- Does the code execute successfully?
- Is the code documented and commented sufficiently such that it is easy to read and follow?
- Does the code contain sufficient exception handling?
- Does the code contain no deprecation warnings?
- Does the code contain any necessary additions/changes to `docs/source/*.rst` files?
- Does the code include any necessary new dependencies or dependency updates?
- Does the code include any necessary unit tests?

#### Pertaining to the pull request:

- Does the PR have a concise and descriptive title?
- Does the PR have a sufficient description as to make it clear what the reasons for the changes are?
- Is the PR merging into `upstream/master` from `user/branchname`?
- Are you listed as an assignee to the PR?
- Does the PR have proper labels?

## Checklist for Reviewers

#### Pertaining to the pull request:

- Does the PR have a concise and descriptive title?
- Does the PR have a sufficient description as to make it clear what the reasons for the changes are?
- Is the PR merging into `upstream/master` from `user/branchname`?
- Does the PR have at least one assignee?
- Does the PR have proper labels?
- Is the PR no longer a work in progress?
- Does the Jenkins build pass?

#### Pertaining to the code:
- Does the code conform to the [`pyql` Style Guide](https://github.com/spacetelescope/jwql/blob/master/style_guide/style_guide.md)?
- Is the code documented and commented sufficiently such that it is easy to read and follow?
- Does the code execute successfully?
- Does the code contain sufficient exception handling?
- Does the code contain no deprecation warnings?
- Does the PR contain any necessary additions/changes to `docs/source/*.rst` files?
- Does the PR include any necessary new dependencies or dependency updates?
- Does the PR include any necessary unit tests?
- Does the code work as intended when testing in the production environment?