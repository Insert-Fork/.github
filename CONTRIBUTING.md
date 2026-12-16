# Contributing to Insert Fork

Thanks for being here. You can join an open game, lead one, propose another or bring your own. Code, 3D models, art, sound, levels, translations, playtesting and good bug reports all count.

## Join an open game

Several games are open at the same time, so you don't have to wait for your turn. The list is on [our front page](https://github.com/Insert-Fork).

Each game has an issue with its first version and its first tasks. Comment on it to say which task you'll take. Once there's something running, the game gets its own repo and the tasks move there.

Our own games are built in [Godot](https://godotengine.org), so they can share parts. If you make something another game could use, such as a camera, car handling or a menu, keep it in its own folder with a short note on how to use it.

## Lead a game

Every game needs someone who decides what goes in. You don't need to be the best programmer. You need to play it often, review what people send and say no sometimes.

To lead one, comment on its issue with what you'd build first and how much time you have.

## Propose a game

[Tell us about it](https://github.com/Insert-Fork/.github/issues/new?template=propose-a-game.yml). It opens as soon as someone commits to leading it. Think of the smallest version you could play: for a racing game, that's one car and one track with handling that feels right.

## Vote on what's next

We don't vote on which game gets made. We vote inside each game, on things like the next track, the next district or which feature comes first. Add a 👍 to the issues you want most. The lead has the final say and explains it.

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

Each repo has at least one maintainer who reviews and merges. The person who leads a game is its first maintainer. Maintainers listen to votes and playtests, but they have the final say on their game.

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
