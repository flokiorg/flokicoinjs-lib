
[//]: # (This is partially derived from https://github.com/bitcoin/bitcoin/blob/6579d80572d2d33aceabbd3db45a6a9f809aa5e3/CONTRIBUTING.md)

# Contributing to flokicoinjs-lib

## Sending a change

1. Fork [flokiorg/flokicoinjs-lib](https://github.com/flokiorg/flokicoinjs-lib) on GitHub, make your change on a branch, and open a pull request.
2. A member brings it to Flokicoin's own git server, where we review and merge. Your commits keep your name.
3. Within three days your pull request gets one answer, and it is closed with it:
   - **It's in**, with a link to the commit. GitHub's copy of `main` shows it soon after.
   - **It isn't**, with the reason and what would change that. To try again, open a new pull request.

GitHub shows your pull request as closed, not merged, even when your change is in: the merge happens on our server.
We can't write comments on GitHub, so please don't wait for questions there. Say in the pull request what the change does
and why.

Found a bug you can't fix yourself? Use the [bug report form](https://github.com/flokiorg/flokicoinjs-lib/issues/new/choose). We read every report and
fix what we can, but we can't answer there. Never post your seed or keys.

Found a security hole? Write to security@flokicoin.org, never here.

Have an idea for something new? Send it as a [FEP](https://github.com/flokiorg/feps#the-fep-process). Our community is on
Nostr, and [the way in opens soon](https://docs.flokicoin.org/join).

Members bring a pull request over as [feps describes](https://github.com/flokiorg/feps/blob/main/CONTRIBUTING.md#for-members-bringing-a-pull-request-over),
with this repository's name in place of `feps`.

Firstly in terms of structure, there is no particular concept of "flokicoinjs developers" in a sense of privileged people.
Open source revolves around a meritocracy where contributors who help gain trust from the community.

For practical purpose, there are repository "maintainers" who are responsible for merging pull requests.

We are always accepting of pull requests, but we do adhere to specific standards in regards to coding style, test driven development and commit messages.


## Communication Channels
Send changes as pull requests on GitHub (see "Sending a change"). Our community is on Nostr, and [the way in opens soon](https://docs.flokicoin.org/join).


## Workflow
The codebase is maintained using the "contributor workflow" where everyone without exception contributes patch proposals using "pull requests".
This facilitates social contribution, easy testing and peer review.

To contribute a patch, the workflow is as follows:

  1. Fork and clone it on GitHub (see "Sending a change")
  1. Create topic branch
  1. Commit patches
  1. Push your branch and open a pull request on GitHub (see "Sending a change")

[Commits should be atomic](https://en.wikipedia.org/wiki/Atomic_commit#Atomic_commit_convention) and diffs easy to read.

If your pull request is accepted for merging, you may be asked by a maintainer to squash and or [rebase](https://git-scm.com/docs/git-rebase) your commits before it is merged.

Please refrain from creating several pull requests for the same change.

Patchsets should be focused:

	* Adding a feature, or
	* Fixing a bug, or
	* Refactoring code.

If you combine these, the PR may be rejected or asked to be split up.

The length of time required for peer review is unpredictable and will vary from pull request to pull request.

Refer to the [Git manual](https://git-scm.com/doc) for any information about `git`.


## Regarding TypeScript
This library is written in TypeScript with eslint, prettier, and the tsc transpiler. These tools will help during testing to notice improper logic before committing and sending a pull request.

Some rules regarding TypeScript:

* Modify the typescript source code in an IDE that will give you warnings for transpile/lint errors.
* Once you are done with the modifications, run `npm run format` then `npm test`
* Running the tests will transpile the ts files into js and d.ts files.
* Use `git diff` or other tools to verify that the ts and js are changing the same parts.
* Commit all changes to ts, js, and d.ts files.
* Add tests where necessary.
* Submit your pull request.

Using TypeScript is for preventing bugs while writing code, as well as automatically generating type definitions. However, the JS file diffs must be verified, and any unverified JS will not be published to npm.


## We adhere to Bitcoin-Core policy
Bitcoin script payment/script templates are based on community consensus,  but typically adhere to bitcoin-core node policy by default.

- `flokicoinjs.script.decompile` is consensus bound only,  it does not reject based on policy.
- `flokicoinjs.script.compile` will try to adhere to bitcoin-core `IsStandard` policies rules. (eg. minimalpush in https://github.com/bitcoinjs/bitcoinjs-lib/pull/638)

Any elliptic curve `sign` operations should adhere to `IsStandard` policies, like `LOW_S`, but `verify` should not reject them [by default].

If you need non-standard rejecting `decoding`, you should use an external module,  not this library.

#### TLDR
Where "standards compliant" refers to the default policies of bitcoin-core,  we adhere to the following:
- Any "creation" event must create standards-compliant data (standards bound)
- Any "validation" event must allow for non-standards compliant data (consensus bound)

For stricter validation,  use an external module which we [may have] provided.
