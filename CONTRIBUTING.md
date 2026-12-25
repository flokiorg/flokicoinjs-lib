
[//]: # (This is partially derived from https://github.com/bitcoin/bitcoin/blob/6579d80572d2d33aceabbd3db45a6a9f809aa5e3/CONTRIBUTING.md)

# Contributing to flokicoinjs-lib

## Sending a change

This repository lives on Flokicoin's own git server, `grasp.flokicoin.org`. Pull requests, reviews and
merges happen there; the GitHub copy is a read-only mirror of `main` and takes no pull requests.

1. Install [ngit](https://ngit.dev) and log in with your Nostr key: `ngit login`.
2. Clone: `git clone nostr://npub1lfwkfe3kt60wa3nqeysmwz3t7h7n3p0zpruqd7yzlqf500rnp68qxzkjuj/grasp.flokicoin.org/flokicoinjs-lib`
3. Work on a branch named `pr/<what-it-does>`, commit, then open the pull request:
   `git push -u origin pr/<what-it-does>`. The first commit's message becomes its title.
4. Update it after review with `git push`; the maintainers merge it on grasp, and GitHub follows.

Questions go to the Flokicoin community's help channel.

Firstly in terms of structure, there is no particular concept of "flokicoinjs developers" in a sense of privileged people.
Open source revolves around a meritocracy where contributors who help gain trust from the community.

For practical purpose, there are repository "maintainers" who are responsible for merging pull requests.

We are always accepting of pull requests, but we do adhere to specific standards in regards to coding style, test driven development and commit messages.


## Communication Channels
Pull requests on grasp (see "Sending a change") and the Flokicoin community's channels are the places to talk.

Otherwise, in order of preference:
* #flokicoinjs-dev:matrix.org on Matrix (A part of the #flokicoinjs-space:matrix.org "Space")
* #flokicoinjs on libera.chat IRC


## Workflow
The codebase is maintained using the "contributor workflow" where everyone without exception contributes patch proposals using "pull requests".
This facilitates social contribution, easy testing and peer review.

To contribute a patch, the workflow is as follows:

  1. Clone it from grasp (see "Sending a change")
  1. Create topic branch
  1. Commit patches
  1. Push your branch to grasp as a pull request (see "Sending a change")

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
- `flokicoinjs.script.compile` will try to adhere to bitcoin-core `IsStandard` policies rules. (eg. minimalpush in https://github.com/powchain/flokicoinjs-lib/pull/638)

Any elliptic curve `sign` operations should adhere to `IsStandard` policies, like `LOW_S`, but `verify` should not reject them [by default].

If you need non-standard rejecting `decoding`, you should use an external module,  not this library.

#### TLDR
Where "standards compliant" refers to the default policies of bitcoin-core,  we adhere to the following:
- Any "creation" event must create standards-compliant data (standards bound)
- Any "validation" event must allow for non-standards compliant data (consensus bound)

For stricter validation,  use an external module which we [may have] provided.
