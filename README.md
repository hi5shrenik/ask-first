# Ask first

AI drafts sound empty because the AI did not know what happened. **Ask first** is a skill for Claude that asks you up to three short questions about your draft, then rewrites it with your answers.

If an answer holds something private, it stays out of the text, and the skill tells you what it left out.

## What it looks like

This is one of the test texts. The people are made up.

**The AI draft**

> Subject: Important Update Regarding Your February Booking
>
> Dear Declan,
>
> I hope this email finds you well. Thank you so much for choosing to stay at our guest house this February.
>
> Unfortunately, I am writing with some disappointing news. Due to unforeseen ceiling damage in your room, I regret to inform you that I have no choice but to cancel your booking. The safety and comfort of our guests is always our top priority, and the room is simply not in a condition to welcome you.
>
> I completely understand how frustrating this must be, and I sincerely apologise for any inconvenience caused. Please rest assured that you will receive a full refund of everything you have paid.
>
> Thank you for your patience and understanding during this challenging time. If you have any questions or concerns, please don't hesitate to reach out. I truly hope we will have the opportunity to welcome you in the future.
>
> Warm regards,
> Noreen

**It asks**

> A few things would help me make this sound like you:
>
> 1. "Unforeseen ceiling damage": what happened to the ceiling?
> 2. "You will receive a full refund": when will Declan get it?
> 3. "I truly hope we will have the opportunity to welcome you in the future": is there anything you can offer Declan instead, either other dates or somewhere else to stay?
>
> Short answers are fine, and you can say skip.

**The person answers**

> 1. the roof leaked tuesday and part of the ceiling came down in his room. I'd seen a damp patch there in November to be honest with you and never got the roof looked at, so unforeseen is a bit rich
> 2. I'm doing it today, the full 240 back on his card. 3 to 5 working days I think but don't hold me to it
> 3. my friend Bríd Moran has a B&B two miles nearer the town, she's holding a double for him till Thursday the 14th of January. Sea view, a shower but no bath, €130 a night

**The finished email**

> Subject: I've had to cancel your February booking
>
> Dear Declan,
>
> I'm sorry to be writing with this. The roof leaked on Tuesday and part of the ceiling came down in your room, so I have to cancel your stay in February.
>
> I'm sending your money back today, the full €240, to your card. I think it takes 3 to 5 working days to land, but don't hold me to that.
>
> I didn't want to leave you stuck, though. My friend Bríd Moran has a B&B two miles nearer the town than me, and she's holding a double for you until Thursday 14 January. It's €130 a night. You'd have a sea view and a shower (no bath). If you'd like it, let me know before the 14th.
>
> I'd have liked to have you here, and I hope I will another time.
>
> Warm regards,
> Noreen

Under the email it said that the damp patch had been left out, and offered to put it in.

## Install

For Claude Code, clone it into your skills folder:

```
git clone https://github.com/hi5shrenik/ask-first ~/.claude/skills/ask-first
```

Then paste a draft and say "use ask-first on this". You can answer "skip" to any question.

In other AI tools, give the tool `SKILL.md` and `rewrite/RULES.md` together. I have not tested it outside Claude.

## How it did in a test

Five new texts, each rewritten three ways. Two AI judges scored them without knowing which was which, and a third checked the facts.

| Out of 10 | Overall | Voice | Judges' first choice | Serious slips |
|---|---|---|---|---|
| Ask first | 8.51 | 7.65 | 4 of 10 | 0 |
| Aboudjem's humanizer 0.8.5 | 6.30 | 6.05 | 0 of 10 | 0 |
| Aboudjem's, given our questions and the answers | 8.51 | 8.10 | 6 of 10 | 1 |

The third row matters. Given the same answers, Aboudjem's rules write just as well. The gain comes from asking first. Aboudjem's skill often points out the missing details too, but after it has written the text.

This is a small test: five texts, one writing model, and AI judges. Claude helped to write the skill and ran the test. An earlier draft failed its test, and that result is in [`test/RESULTS.md`](test/RESULTS.md) with all the texts.

## Credit

The rewriting rules in `rewrite/` are [Aboudjem's humanizer](https://github.com/Aboudjem/humanizer-skill), version 0.8.5, unchanged and used under its MIT licence (`rewrite/LICENSE`).

The questions and the privacy step were created by Shrenik Shah and are under the licence in `LICENSE`.

---

Made by Shrenik Shah, founder and managing partner of [Kalviro Ventures](https://www.kalviroventures.com).
