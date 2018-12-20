The following is a guide to be used for contributors and reviewers of `jwql` project pull requests.  Note that this document only offers guidelines and should not be treated as fully comprehensive, foolproof list that must be used in all situations.  If the contributor and reviewer can answer "yes" to all of the following questions, then conceivably the proposed changes can be deemed acceptable and the subsequent PR can be merged. 

## Checklist of Contributors

- Does the code conform to the [`pyql` Style Guide](https://github.com/spacetelescope/jwql/blob/master/style_guide/style_guide.md)?
- Is any of the code functionality already implemented in native or third-party python libraries?
- 


## Checklist for Reviewers

- Does the PR have a concise but descriptive title?
- Does the PR have a sufficient description as to make it clear what the reasons for the changes are?
- Is the PR merging into `upstream/master` from `user/branchname`?
- Does the PR have at least one assignee?
- Does the PR have proper labels?
- Is the PR no longer a work in progress?
- Does the code conform to the [`pyql` Style Guide](https://github.com/spacetelescope/jwql/blob/master/style_guide/style_guide.md)?
- Is the code commented and documented sufficiently as to be easy to read and follow?
- Does the code execute successfully?
- Does the code contain sufficient exception handling?
- Does the code contain no deprecation warnings?
- Does the PR include any necessary new dependencies or dependency updates?
- Does the PR include any necessary unit tests?
- Is the code accompanied with proper API documentation (i.e. docstrings and any new `docs/` files)?
- Does the Jenkins build pass?
- Does the code work as intended when testing in the production environment?
