# Have a question?
Open a new [issue](https://github.com/dragdev-studios/RiftGun/issues/new) with the title "[QNA] +{question}", replacing `{question}` with your question.

---

## Is there one-way rifts?
Yes. `bot.load_extension("riftgun.oneway")`
## Can I load both one-way and two-way?
No. Since OneWay is a subclass of the regular riftgun cog, it has the exact same commands and whatnot.
## Did this create "rifts.min.json"?
Yes. This is the configuration file the bot uses to determine what rifts are opened. This is a minified JSON file, which can be edited how you like, **however you should only edit it manually if the commands aren't working.**
## Isn't this a bit shadey?
Nope. Some people may misuse it in ways other than its intentional use, but that's none of my buisness. I made this module as an easy way to provide support.
## How do I make it so it doesn't send "A rift has opened" or "The rift collapsed"?
`[p]open/close False <channel>`

E.G: `/open False #general`
## What does the bot send to the other side?
* Message content (-mentions, all mentions transformed into @ + name)
* The first message attachment
* The first message embed
* Who sent the message