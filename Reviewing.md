As an Odoo employee, how to review external (and internal) pull requests:

## What to Review

- List of PR from the community:
  - [odoo/odoo](https://github.com/odoo/odoo/pulls?q=is%3Apr+is%3Aopen+-label%3ARD++-label%3AOE+sort%3Aupdated-desc)
  - [odoo/enterprise](https://github.com/odoo/enterprise/pulls?q=is%3Apr+is%3Aopen+-label%3ARD+-label%3AOE+sort%3Aupdated-desc)

## Targeting stable?
- See [Stability Guidelines](https://github.com/odoo/odoo/wiki/Contributing#what-does-stable-mean)
- Not breaking anything is not enough, a patch **must fix a bug**
- Some customisations or modules (officials or not) may rely on a behaviour, changing it will break these modules
  - No new feature
  - No change of field definition
  - No new SQL constraint
  - No change of `_order`
  - No change of signature on public methods
  - No hook method (helping to modify standard behaviour)
  - No code cleaning or cosmetic changes
  - No change of translatable content (labels, templates, messages,...)
- The older the version is, the stricter you must be
  - The older a version is, the bigger is the risk of [somebody](https://xkcd.com/1172/) relying on a weird behaviour

## Targeting master?

- New features and change of behaviour are accepted
- No need to worry about translations (no changes in `.po` or `.pot` files)
- Use the [Security Checklist](https://www.odoo.com/r/pr-seclist)

## Commit message?

- See [Commit Message Guidelines](https://www.odoo.com/documentation/master/contributing/development/git_guidelines.html#commit-message-structure)
- In 90% of the time, the commit message does not respect our guidelines, don't be lazy, change it!
- Explain the **why**, not **what**

## CLA failing?

- See [sign the CLA](https://www.odoo.com/sign-cla)
- The verification is based on the last **commit email address**
  - Add `.patch` at the end of the URL to find it easily
- The verification is based on the **source** branch, not target, make sure it is rebased

## Translations?

- See [translation guidelines](https://github.com/odoo/odoo/wiki/Translations)
- Never change `.po` files
  - to be done on Transifex
  - a few exceptions are allowed like localisations or branches/languages not on Transifex
- Adapt the `.pot` if adding or removing terms (in stable)
- Modifying existing term will make it untranslated for many people

## Fetching the code

The code is probably on a new remote, to test it (and adapt it if needed) you have to add the remote and branch.

![github](https://user-images.githubusercontent.com/564822/65599803-ef0dda00-df9e-11e9-8a19-d38b4c2f8dee.png)

- To help you, add the [get-br alias](https://github.com/mart-e/odoo-scripts/blob/master/git/config#L29) to your `~/.gitconfig`
- `$ git get-br remote-name:branch-name`
- `$ git commit --amend`  modify the commit message
- `$ git rebase odoo/12.0`  rebase branch (and squash?)
- `$ git push -f`  push force (or consider [`--force-with-lease`](https://www.atlassian.com/blog/it-teams/force-with-lease)) on **target** branch
  - in most cases you have the rights to do it ([allowed by default](https://help.github.com/en/articles/allowing-changes-to-a-pull-request-branch-created-from-a-fork))
  - if not you have to create a branch on `odoo-dev` with the amended code, create pr,...
- `@robodoo r+`
- Remove the added remote and branch
    - `$ git branch -D branch-name`
    - `$ git remote remove remote-name`
    - or, if you are lazy, use the [rem-br alias](https://github.com/mart-e/odoo-scripts/blob/master/git/config#L76)
        - `$ git rem-br remote-name:branch-name`

## Be nice

Last but not least, **be nice** to people!

Somebody took the time to create a contribution to Odoo. They may not be professional developers nor they know our specific guidelines. They may not know all the corner cases or how to use git properly.

Most of the time the contributions will not be good enough on the first try or may even be rejected. Explain why you can not accept a patch.

## See also

- [Contributing Guidelines](https://github.com/odoo/odoo/wiki/Contributing)
- Google's guide on [How to do a code review](https://google.github.io/eng-practices/review/reviewer/)