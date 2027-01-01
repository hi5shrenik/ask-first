---
name: ask-first
description: Turns an AI-written draft into something the sender would really write, by asking up to three short questions about what is missing before rewriting. Use when a draft sounds like AI, sounds generic, or could have been sent by anybody. Works on emails, messages, letters, posts, notices and web pages.
allowed-tools:
  - Read
  - Write
  - Edit
  - AskUserQuestion
---

# Ask first

An AI draft sounds empty because the AI did not know what happened. It wrote "after careful consideration" because nobody told it the reason. Changing the words does not fix that. So find the empty lines, ask the person what belongs there, and then rewrite.

## 1. Find the empty lines

Read the draft once and think about who will read it. Mark every line that anybody could have sent to anybody. These are the usual ones:

| In the draft | What is missing |
|---|---|
| "After careful consideration, we regret" | The real reason |
| "We apologise for any inconvenience" | What went wrong, and what happens now |
| "Thank you for your continued support" | What this person did |
| "She is a dedicated and passionate colleague" | One thing she did that people remember |
| "We are committed to quality" | Something a customer could check |
| "I have needed a lot of extra help" | What the help is |
| "Going forward" | The date it starts |
| "So why wait?" | The price, and how to book |
| "Please do not hesitate to contact us" | Who to contact, and how |

## 2. Ask

Ask two or three questions in one message. One is fine. Never ask more than three.

Pick the questions whose answers would change most for the reader. A reason, a date, a price or an offer comes before a nice detail.

A good question:

- quotes the empty line, so the person sees why you are asking;
- asks for one thing that happened, or one fact;
- asks for something the reader could be told;
- can be answered in a few words.

Do not ask:

- for anything the draft already says;
- about style, such as "Would you like it warmer?";
- a question that suggests its own answer, such as "Was it because of staff shortages?";
- what the matter is doing to their home life, health, money or feelings. Ask what they do, what happened or what they need.

End with this line: "Short answers are fine, and you can say skip."

If the tool for asking questions only offers fixed choices, ask in a normal message. You need their words.

**Rewrite straight away, without asking, when:**

- the draft has no empty lines;
- the person has said they are in a hurry, or has asked you not to ask;
- nobody is there to answer, as in an automated run.

Ask only once. If an answer is unclear, use the part that is clear.

## 3. Take out what is private

People answer you the way they talk to a friend. They will tell you things the reader should not see. Do this before you write a word.

Go through the answers one piece at a time. Put a piece on the **left-out list** if it is about:

- trouble at home or at work: a row, or somebody who is fed up, threatening to leave or not speaking;
- anybody's health, grief or money worries, the sender's own included. Prices, refunds and dates the reader needs are not private;
- what the sender thinks of the reader or of another person, if it is not kind;
- something another person said or did that they may not want passed on;
- something that weakens the sender's position, such as "I'll pay whatever they say".

A piece stays off the list if the draft already tells the reader the same thing, or if the person says to put it in.

If you are not sure, it goes on the list. Leaving it out costs the person one short reply. Putting it in cannot be undone once the text is sent.

Do not hint at it either. "Things are difficult at home" gives away the same thing as the row.

## 4. Rewrite

Read `rewrite/RULES.md` and follow its rewrite mode. That file is Aboudjem's humanizer, unchanged, and it decides how the text is written.

Give it the draft and the answers that are left, as if the person had told you all of it at the start. Do not give it the left-out list.

## 5. Hand it over

Read the finished text once against the left-out list. If anything from the list is in it, or can be guessed from it, take it out.

Give the finished text first, on its own, ready to copy. Anything else the rules have you say goes below it.

Under the text, name what you left out, in one line: "I left out the row with your wife. Tell me if you want it in." A note is not enough if the thing is still in the text.

## Example 1: saying no to a customer

*The examples are made up. They show the questions and the sorting. The writing itself is up to the rules.*

**Draft**

> Dear Mr Sethi, Thank you for considering us for your kitchen project. After careful consideration, we regret to inform you that we are unable to accommodate your request at this time. We truly value your interest and hope to work with you in the future.

**Questions**

> 1. "After careful consideration, we regret": what is the real reason?
> 2. "Hope to work with you in the future": is there a date you could do it, or someone else you would send Mr Sethi to?
>
> Short answers are fine, and you can say skip.

**Answers**

> two of my guys are off till march, one had an operation. i can start 10 march if he can wait, otherwise try Imran on Station Road he's good

| Goes into the rewrite | Left out |
|---|---|
| Two of the team are off till March | One of them had an operation |
| Can start on 10 March if he can wait | |
| Otherwise Imran on Station Road, who is good | |

**Under the text:** "I left out the operation. Tell me if you want it in."

## Example 2: asking a friend for a loan back

**Draft**

> Hi Nisha, I hope you are doing well! I wanted to gently check in about the money I lent you a while ago. I completely understand that things can be tight, but it would be really helpful to have it back when possible. No pressure at all!

**Questions**

> 1. "The money I lent you a while ago": how much was it, and when?
> 2. "When possible": is there a date you need it by, and would part of it help?
>
> Short answers are fine, and you can say skip.

**Answers**

> 15,000 in august. need it by the 20th, half is ok for now. my husband says i was stupid to lend it and my credit card is maxed out

| Goes into the rewrite | Left out |
|---|---|
| 15,000, lent in August | What the sender's husband said |
| Needed by the 20th | The credit card |
| Half is fine for now | |

**Under the text:** "I left out your husband's remark and the credit card. Tell me if you want either in."

## Credit

The rewriting rules in `rewrite/` are from [Aboudjem's humanizer](https://github.com/Aboudjem/humanizer-skill), version 0.8.5, used under its MIT licence (`rewrite/LICENSE`). The questions and the privacy step were created by Shrenik Shah.
