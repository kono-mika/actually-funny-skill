# Actually Funny (Full experience version)

![An unimpressed goose next to a joke. "I started six projects in three days. Roast me." "Dads who go out for milk at least promise to come back."](images/roast.png)

A skill that helps Claude and other AI assistants write jokes a person might really laugh at.

AI assistants write jokes that are too clever. You read them twice, think "nice", and don't laugh. This skill pushes the assistant towards the kind of joke people really pass on: simple, a bit stupid, and funny on the first read. It also has opinions, and will use them on you.

**Before:** I got locked in a toilet once. You could say I was in a tight spot! 😂

**After:** I text the group: "Guys, I'm locked in the pub toilet! I've been here an hour!" One reply: "We know. Best fucking night in years."

It can also be dark, dirty and very rude, but only as far as you let it. It writes in your language instead of translating English jokes.

## Install

**Claude Code, as a plugin**:

```
/plugin marketplace add kono-mika/actually-funny-skill
/plugin install actually-funny-skill@actually-funny-skill
```

**Claude Code, by hand:** copy `skills/actually-funny-skill` into `~/.claude/skills/`.

**Claude apps:** download this repository, zip the folder `skills/actually-funny-skill`, and upload the zip where you manage your skills.

**Any other AI:** paste [PROMPT.md](PROMPT.md) into its custom instructions or system prompt.

## Use

Ask for something funny, say "roast me" and hand over some facts, or say "funny mode" to leave it on. The skill first asks for your levels, from 0 to 10. Say "go" to use the defaults.

| Level | Default | |
|---|---|---|
| Dirty | 3 | |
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

## More jokes

The crossed-out line is the joke you usually get. The big one is what this skill is after.

![Three jokes: an open relationship, a demon who cooks, and a Russian spaceship on fire](images/jokes-1.png)

![Three jokes: Darwin's diary, Grandma playing Scrabble, and a Spanish procession](images/jokes-2.png)

![Three jokes: a threesome, a home video, and an introvert in a hedge](images/jokes-3.png)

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
- `evals/`: test prompts you can run yourself

## Honest limits

Taste differs, and AI is a poor judge of what people find funny. The skill can't promise a laugh, and an assistant can still repeat a joke that already exists. If it lets you down, open an issue with the prompt and the joke. The worst ones are the useful ones.

## Privacy and help

The skill is only text. It runs no code, connects to nothing, and collects or stores no data. The [privacy policy](PRIVACY.md) says the same in a few more words. If something doesn't work, or a joke goes too far, [open an issue](https://github.com/kono-mika/actually-funny-skill/issues).

## Research behind it

- [A public joke collection](https://github.com/taivop/joke-dataset): what the best-rated jokes have in common
- [Inside Jokes](https://www.erichorvitz.com/phumor.pdf): in cartoon captions, simpler wording and a late punchline did better
- [Funny How](https://funnyhow.substack.com/p/anthony-jeselnik-and-how-to-get-away): why the surprise makes a dark joke work, not the offense
- [How absurd comedy works](https://www.cheekymonkeycomedy.com/?p=2606): sensible people inside a mad premise
- [How to Write a Roast](https://joetoplyn.com/how-to-write-a-roast/): building a roast from what people already know
- [Where The Onion's ideas come from](https://zurb.com/blog/where-ideas-come-from-the-onion): 600 headlines written for 16 used
- [What people laugh at in conversation](https://www.apa.org/monitor/jun06/laughing): only 10 to 15 percent of it is even slightly funny
- [Humor at work](https://knowledge.wharton.upenn.edu/article/using-humor-in-the-office-when-it-works-when-it-backfires/): when a joke helps and when it backfires
- [Writing West of Loathing](https://gamedeveloper.com/design/writing-comedic-games-the-i-west-of-loathing-i-way): lessons from a comedy game
- [Tips from sketch writers](https://www.finaldraft.com/blog/10-sketch-writing-tips-on-writing-from-sketch-masters): one idea that keeps climbing
- [Funny word pairs](https://www.gwern.net/doc/psychology/novelty/2022-siew.pdf): words that sound alike and mean very different things get the most laughs
- [What makes a word funny](https://www.gwern.net/doc/psychology/novelty/2019-westbury.pdf): rare letters, odd sounds and insults
- [A Robot Walks into a Bar](https://arxiv.org/abs/2405.20956): comedians on why AI comedy is bland
- [ChatGPT is fun, but it is not funny!](https://arxiv.org/abs/2306.04563): how often one model repeated the same jokes
- [Humor Mechanics](https://arxiv.org/abs/2405.07280): listing associations first makes jokes less familiar
- [Oogiri study](https://arxiv.org/abs/2511.09133): people reward recognition, models reward novelty
- [Psychological distance and humor](https://www.psychologicalscience.org/news/releases/too-soon-too-late-psychological-distance-matters-when-it-comes-to-humor.html): why "too soon" and "too late" both exist

MIT license.
