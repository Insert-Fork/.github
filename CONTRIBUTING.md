# Contributing to Insert Fork

Thanks for being here. You can help choose a game and build it with us, work on one that's already under way, or bring your own. Code, 3D models, art, sound, levels, translations, playtesting and good bug reports all count.

## Choose a game with us

Any genre, any size and any engine, as long as the game's own code is open source.

- **Vote** with a 👍 on the [proposals](https://github.com/Insert-Fork/.github/issues?q=is%3Aissue+label%3Aproposal+sort%3Areactions-%2B1-desc) you'd like to play. If you'd also work on one, say so in a comment and tell us what you'd do.
- **Propose** [another game](https://github.com/Insert-Fork/.github/issues/new?template=propose-a-game.yml) if yours isn't there.

We start with the proposal that has the most votes and enough people ready to work on it. Votes alone aren't enough: a game with a hundred fans and nobody to build it has to wait.

A small group then makes the first playable version. For a racing sim, that's one car and one track with handling that feels right. Once it runs, we open a list of tasks for everyone.

## Bring your own game

[Tell us about it](https://github.com/Insert-Fork/.github/issues/new?template=bring-a-game.yml). It needs to:

- run, even if it's rough
- have a README that explains how to open and play it
- have a license that lets other people change it
- have you, or someone else, as its maintainer

You stay in charge of it. We give it a repo here, next to the other games, where people can find it and help.

## Make a change

1. **Find something to do.** Issues labelled `good first issue` are a good place to start. If your idea isn't listed, open an issue first, so you don't spend a weekend on something that won't be merged. Typos and small fixes can skip this.
2. **Fork the repo** and create a branch.
3. **Keep it small.** One pull request does one thing. Small changes get reviewed much sooner.
4. **Play it.** Run the game and try your change the way a player would. Run the tests if the repo has them.
5. **Open a pull request.** Say what changes for the player. Add a screenshot or a short clip if it's something you can see.

Please keep no more than two open pull requests per person in each repo, so reviews don't pile up.

## What gets merged

A maintainer checks that:

- the game is better, or at least no worse, to play
- the tests pass
- somebody can explain every part of the change
- the code, art and sound can legally be used here

Fun is a judgement call and people will disagree about it. When that happens, we play both versions and the maintainer decides.

## Using AI

It's welcome. Tell us when you used it, understand what you submit, and play it before you send it. The full rules are in [AI_POLICY.md](AI_POLICY.md).

## Originality

Being inspired by a game you love is fine. Copying it isn't.

- Don't submit code, art, music, sound, names or characters from another game.
- Don't submit decompiled or leaked code.
- Don't make something a player could mistake for the original.
- If you use third-party assets, link the source and its license in the pull request.

## Who decides

Each repo has at least one maintainer who reviews and merges. Maintainers listen to votes and playtests, but they have the final say on their game.

If you contribute regularly and review other people's work well, you can be invited to become a maintainer.

If you want to take a game somewhere we don't, fork it. That isn't a hostile act here. It's the point.

## Licenses

Each game chooses its own open source license, stated in its repo. If a repo doesn't say, these apply:

| What | License |
| --- | --- |
| Game code | [MIT](https://opensource.org/license/mit) |
| Models, art, sound, music and writing | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

Both let anyone use, change and sell the work as long as they credit it. You keep the copyright on what you make. By opening a pull request, you agree to release it under the license of that repo.

Check that your license fits your engine. Unreal Engine's terms, for example, don't allow its code to be combined with code under licenses like the GPL.
