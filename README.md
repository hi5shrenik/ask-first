# Ask first

AI drafts sound empty because the AI did not know what happened, and it does not know how you write. **Ask first** is a skill for Claude that fixes both:

1. It asks you up to three short questions about your draft, then rewrites it with your answers.
2. If an answer holds something private, it stays out of the text, and the skill tells you what it left out.
3. It can learn how you write. Paste two or three of your own messages and it makes a short style note for next time. You see the note first, and it is saved only if you say yes. Say "forget my style" to delete it.

The style note is a small file on your computer. It does not train the AI model.

## What it looks like

This is one of the test texts, written by draft 4 of the skill, before it could learn a style. The person is made up.

**The AI draft**

> 👗✨ Clothes Swap – Everyone Welcome! ✨👕
>
> Looking to refresh your wardrobe without breaking the bank? Join us for a fun and friendly Clothes Swap at St Aidan's Hall on Saturday 20 February, from 10am to 12 noon!
>
> It's simple: bring along the clothes you no longer wear, and take home something new to you. It's a fantastic way to declutter, save money and help the planet, all while connecting with your local community.
>
> Whether you're a seasoned swapper or a complete beginner, there's something for everyone. Grab a friend, dig out those forgotten gems from the back of your wardrobe, and come along for a morning of sustainable style!
>
> 📍 St Aidan's Hall
> 📅 Saturday 20 February
> ⏰ 10am – 12 noon
>
> We can't wait to see you there! 💚
>
> #ClothesSwap #SustainableFashion #Community

**It asks**

> 1. Your draft doesn't say whether there is a charge. What does it cost to come?
> 2. Your draft asks people to bring clothes they no longer wear. What kind of clothes will you accept?
> 3. Your draft says people take home something new to them. How does choosing clothes work on the day?
>
> Short answers are fine, and you can say skip.

**You answer**

> 1. £2, cash only (it's for the hall's new cooker).
> 2. Anything clean and wearable, including coats, shoes and children's clothes. No underwear. Ten things at most.
> 3. You hand your things in at the door and get a token for each one. We brought tokens in because last time a woman filled two bin bags to sell online.

**You get**

> Clothes swap at St Aidan's Hall
> Saturday 20 February, 10am to 12 noon
>
> Never been to one? You bring clothes you don't wear any more, and take home things other people have brought.
>
> Hand your things in at the door and you'll get a token for each one. You use your tokens to choose what you'd like.
>
> You can bring up to ten things. Anything clean and wearable is fine, including coats, shoes and children's clothes. No underwear, please.
>
> It's £2 to come, cash only, and the money is for the hall's new cooker.
>
> Everyone's welcome, so bring a friend if you like.

The woman with the two bin bags stayed out of the post.

## Install

For Claude Code, clone it into your skills folder:

```
git clone https://github.com/hi5shrenik/ask-first ~/.claude/skills/ask-first
```

Then paste a draft and say "use ask-first on this". You can answer "skip" to any question.

In other AI tools, give the tool `SKILL.md` and `rewrite/RULES.md` together. I have not tested it outside Claude.

## How it did in a test

Five new texts for five made-up people. Two AI judges scored every version without knowing which was which, and a third AI checked the facts. This is draft 5 of the skill.

| Out of 10 | Overall | Voice | Judges' first choice |
|---|---|---|---|
| Ask first, with a style note | 8.20 | 8.00 | 5 of 10 |
| Ask first, without a style note (draft 4) | 8.16 | 5.95 | 3 of 10 |
| Aboudjem's humanizer 0.8.5 | 6.89 | 5.10 | 2 of 10 |
| blader's Humanizer 5.0.2 | 5.70 | 3.30 | 0 of 10 |

Please read these with the scores:

- **Only ask-first saw how the five people write**, because it is the only one of the three that asked for samples. The voice score shows what that step adds. It does not show that our writing rules are better. They are Aboudjem's rules. Aboudjem's skill can also read a style file if you write one yourself, and I did not test it that way.
- **Given our questions and the answers, Aboudjem's skill scored as well as ours or a little better** in four earlier rounds. The gain comes from asking first.
- **The version here has one change that has not been tested.** With a style note, draft 5 wrote too short and dropped an apology and some offers of help. The skill now tells it to keep them.
- It is a small test: five texts, one writing model and AI judges. Claude helped to write the skill and ran the test. No people have judged it yet.

All the rounds, including the two that did not go our way, are in [`test/RESULTS.md`](test/RESULTS.md).

## Credit

The rewriting rules in `rewrite/` are [Aboudjem's humanizer](https://github.com/Aboudjem/humanizer-skill), version 0.8.5, unchanged and used under its MIT licence (`rewrite/LICENSE`).

The questions, the privacy step and the style note were created by Shrenik Shah and are under the licence in `LICENSE`.

---

Made by Shrenik Shah, founder and managing partner of [Kalviro Ventures](https://www.kalviroventures.com).
