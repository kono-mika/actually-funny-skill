# actually-funny-skill

A skill that helps Claude and other AI assistants write jokes a person might really laugh at.

AI assistants write jokes that are too clever. You read them twice, think "nice", and don't laugh. This skill pushes the assistant towards the kind of joke people really pass on: simple, a bit stupid, and funny on the first read. It also has opinions, and will use them on you.

**Before:** I got locked in a toilet once. You could say I was in a tight spot! 😂

**After:** I text the group: "Guys, I'm locked in the pub toilet! I've been here an hour!" One reply: "We know. Best fucking night in years."

It can also be dark, cheeky and very rude, but only as far as you let it. It writes in your language instead of translating English jokes.

## Two editions

This is the edition for Claude's plugin directory. Its dirty jokes hint and never describe. Everything else is the same as in the [full version on GitHub](https://github.com/kono-mika/actually-funny-skill), where dirty jokes can go further.

## Use

Ask for something funny, say "roast me" and hand over some facts, or say "funny mode" to leave it on. The skill first asks for your levels, from 0 to 10. Say "go" to use the defaults.

| Level | Default | |
|---|---|---|
| Dirty | 3 | Hints only, even at 10 |
| Dark | 4 | |
| Swearing | 2 | At 10, every joke swears and the swearing is the joke |
| Absurd | 4 | |
| Dumb | 6 | |
| Rough on other people | 5 | |
| Rough on you | off | On or off |
| Text, video or both | text | Video jokes are written as short shots |
| Intellect | not set | Leave it alone unless the jokes feel too simple. Turning it up can make them boring |

You can change any of them later, for example "darker" or "swearing 8". When the skill only adds a joke to other work, it doesn't ask and uses the defaults.

Things to try:

- "Make me laugh."
- "Roast me. I own three guitars and can't play any of them. Swearing 8."
- "Write a funny 404 page for a small bakery."
- "Three lines for a cowardly guard in my game: he sees the player, loses the player, finds a body."
- "Dame tres chistes, humor negro 8."

## What's inside

- `SKILL.md`: the method and the first-read test
- `references/levels.md`: what each level means, from 0 to 10
- `references/range.md`: thirteen kinds of humor, from dad jokes to dark, and how to choose
- `references/shapes.md`: six shapes of joke that work, and how to repair one that doesn't
- `references/formats.md`: roasts, toasts, headlines, work messages, posts and web pages
- `references/wordplay-and-sounds.md`: invented words, nicknames and jokes that end on a noise
- `references/swearing.md`: how to swear well, in several languages
- `references/scenes.md`: sketches, film scenes, openings and longer videos
- `references/dark-and-edgy.md`: dark and rough jokes, and where to aim them
- `references/everyday-talk.md`: banter, teasing, real-life stories and talks
- `references/physical-and-timing.md`: jokes you see or hear, from camera reveals to small movements
- `references/characters-and-games.md`: comic characters and game lines

## Honest limits

Taste differs, and AI is a poor judge of what people find funny. The skill can't promise a laugh, and an assistant can still repeat a joke that already exists. If it lets you down, open an issue with the prompt and the joke. The worst ones are the useful ones.

## Privacy and help

The skill is only text. It runs no code, connects to nothing, and collects or stores no data. The [privacy policy](PRIVACY.md) says the same in a few more words. If something doesn't work, or a joke goes too far, [open an issue](https://github.com/kono-mika/actually-funny-skill/issues).

## Research behind it

The advice comes from studies of what people laugh at, from comedy writers explaining their work, and from a person who gave our test jokes marks out of ten. The full version lists the sources.

MIT license.
