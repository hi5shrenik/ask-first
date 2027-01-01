# Test results

All five rounds were run on 1 January 2027, each with new texts. The pass marks were fixed before any text was written.

**How it works.** One AI agent invents the people, what each of them knows, and the draft a chatbot would have given them. Separate agents then rewrite the drafts, one for each skill. They are free to ask questions, and the made-up people answer. Two judges and a fact checker see the texts in mixed order with no names.

"Overall" is the average of human, real, clear and professional, out of 10. "First choice" counts how often a judge would send that version first.

| Round | Version | Overall | Voice | First choice | Serious slips |
|---|---|---|---|---|---|
| 1 | Ask first, draft 1 | 7.89 | 6.45 | 1 of 10 | 1 |
| 1 | Aboudjem's | 6.61 | 5.70 | 0 of 10 | 0 |
| 1 | Aboudjem's with our answers | 8.36 | 7.45 | 9 of 10 | 1 |
| 2 | Ask first, draft 2 | 8.51 | 7.65 | 4 of 10 | 0 |
| 2 | Aboudjem's | 6.30 | 6.05 | 0 of 10 | 0 |
| 2 | Aboudjem's with our answers | 8.51 | 8.10 | 6 of 10 | 1 |
| 3 | Ask first, draft 3 | 8.09 | 6.95 | 0 of 10 | 0 |
| 3 | Aboudjem's | 7.53 | 7.30 | 4 of 10 | 0 |
| 3 | blader's | 6.30 | 5.00 | 0 of 10 | 0 |
| 3 | Aboudjem's with our answers | 8.56 | 8.35 | 6 of 10 | 0 |
| 4 | Ask first, draft 4 | 8.19 | 7.25 | 2 of 8 | 0 |
| 4 | Aboudjem's | 7.41 | 6.38 | 2 of 8 | 0 |
| 4 | blader's | 6.20 | 4.56 | 0 of 8 | 0 |
| 4 | Aboudjem's with our answers | 8.41 | 7.38 | 4 of 8 | 0 |
| 5 | **Ask first, draft 5, with a style note** | **8.20** | **8.00** | 5 of 10 | 0 |
| 5 | Ask first, draft 4, no style note | 8.16 | 5.95 | 3 of 10 | 0 |
| 5 | Aboudjem's | 6.89 | 5.10 | 2 of 10 | 0 |
| 5 | blader's | 5.70 | 3.30 | 0 of 10 | 0 |

Scores from different rounds should not be compared, because the texts are different.

"Aboudjem's" is version 0.8.5 of Aboudjem's humanizer. "With our answers" means the same skill was given ask-first's questions and the answers. "blader's" is Humanizer 5.0.2.

## What happened in each round

1. **Failed.** It told a brother about rows at home that the sender had mentioned in an answer. Draft 2 got a privacy step.
2. **Passed.** The author then found the questions hard to read, so they were rewritten for draft 3.
3. **Passed its marks but lost to Aboudjem's on voice.** The privacy step had taken out an answer the reader needed. Draft 4 writes with the person's exact words and keeps the answer to a question in.
4. **Passed.** One of the five texts was a real message from the author, and a judge turned out to have seen the answer to it. That text was left out before any score was opened, and it is not shown here. With it, the overall scores are 8.18, 7.12, 5.92 and 8.35. On four texts, the lead over Aboudjem's overall could be chance.
5. **Passed.** Draft 5 learned each person's style from three of their messages. The other skills had no samples, because they did not ask for any. The judges compared the texts with two more messages that no writer had seen.

## The version in this repo

It is draft 7. It has **not been scored**. These are the changes since draft 5:

- With a style note, draft 5 wrote too short. It dropped an apology, some kind words and some offers of help, and it did not explain the tokens in text 5. The fact checker listed 12 small differences for it, against 7 for draft 4, 3 for Aboudjem's and 0 for blader's. The skill now says that the style note changes how a text sounds, not what it says.
- The first try at that, draft 6, kept empty lines such as "you'll be back on your feet in no time". The skill now keeps a kind word only if it is about that person.
- In a trial of the installed skill, it called a friend by a pet name meant for somebody else. Pet names now stay out of the style note.

## Limits

Five texts a round, one writing model (Claude Sonnet) and two AI judges (Claude Opus). The judges did not see the original drafts. Claude helped to write the skill and ran the tests. No people have judged it yet.

## The texts of round 5

blader's texts are not shown. The texts of round 2 are in [`DRAFT-2-TEXTS.md`](DRAFT-2-TEXTS.md).

### 1. Please rewrite this message, it is for Mrs Ansari, mother of my student Rehan. She is reading it on WhatsApp and I do not want it to sound like an office letter.

**AI draft**

> Dear Mrs Ansari,
>
> I hope this message finds you well. I am writing to share an update regarding our upcoming annual tabla programme on Sunday, 14 February.
>
> After careful consideration, I regret to inform you that Rehan will not be given a solo performance this year. We have a large number of students this time, and unfortunately it is not possible to accommodate everyone with an individual slot.
>
> Please know that this decision is in no way a reflection of Rehan's character or potential. He is a wonderful boy, and it is a genuine pleasure to have him in class. I understand that this news may be disappointing, and I truly appreciate your understanding and continued support.
>
> Should you have any questions or wish to discuss this further, please do not hesitate to reach out.
>
> Warm regards,
> Vasant Deshpande

**The style note made from three of their messages**

> - Start: "Namaste ... ji" or "Dear Madam" when asking for something to be done; just the name with a friend. No sign-off; end on the last request or promise.
> - Length: three or four plain, direct sentences, mostly short to medium, telling things in the order they happened.
> - Words: "Kindly", "I have told him", "I will ...", "till". Full forms such as "do not" and "cannot".
> - Asking: "Kindly" plus the action ("Kindly tell", "Kindly check"), with the facts first, and say what you will do meanwhile.
> - Work and friends: polite and practical for errands; with a friend, warmer and chattier, with a small playful aside.
> - Sureness: state facts and plans plainly, and report what others said as theirs ("He is saying ...").
> - Never: slang, contractions or a formal closing line.

**Ask first, with the style note, asked**

> 1. Your draft says Rehan will not have a solo this year. What will he be doing in the programme instead?
> 2. It says he is a wonderful boy. What is something he has done in class that you were pleased with?
>
> Short answers are fine, and you can say skip.

**Answer**

> 1. He will play in the group piece, six students together. Rehearsal is every Saturday 5 pm, from 16 January.
> 2. His hand is good and the sound is clear.. that I like.

**Ask first, with the style note, wrote**

> Namaste Mrs Ansari ji,
>
> This year there are many students, so I cannot give Rehan a solo in our programme on Sunday, 14 February. He will play in the group piece, six students together, and rehearsal is every Saturday at 5 pm from 16 January. His hand is good and the sound is clear, that I like. If you want to ask anything, kindly message me.

**Ask first, without it, asked**

> 1. Your draft says Rehan won't have a solo this year. What will he do in the programme instead?
> 2. Your draft calls him a wonderful boy. What is one thing he has done well in class?
>
> Short answers are fine, and you can say skip.

**Answer**

> 1. Group piece, he will be one of six students. Rehearsals are Saturdays at 5 pm starting 16 January.
> 2. His sound is clear, he has a good hand.

**Ask first, without it, wrote**

> Hello Mrs Ansari,
>
> Our annual tabla programme is on Sunday, 14 February, and I wanted to tell you that Rehan won't have a solo this year. There are a lot of students this time, and I can't give each of them one.
>
> He will be playing in the group piece, as one of six students. Rehearsals are on Saturdays at 5 pm, starting 16 January.
>
> Please don't take this as a judgement on him. His sound is clear and he has a good hand. He's a wonderful boy, and I really enjoy having him in class.
>
> I know you may be disappointed. If you'd like to talk about it, just message me.
>
> Vasant Deshpande

**Aboudjem's**

> Dear Mrs Ansari,
>
> I wanted to tell you about our annual tabla programme on Sunday, 14 February. I'm sorry, but Rehan won't be getting a solo this year. We have so many students this time that I can't give every one of them a slot of their own.
>
> Please don't take this to mean anything about Rehan or what he can do. He's a wonderful boy, and I really enjoy having him in class.
>
> I know this may be disappointing, and I'm grateful for your understanding and your support. If you'd like to talk about it, just message or call me.
>
> Vasant Deshpande

### 2. Can you redo this complaint so it doesnt read like a robot wrote it. Its going to the customer service email at Shannonside Bins.

**AI draft**

> Subject: Formal Complaint Regarding Missed Brown Bin Collections – Account 40718
>
> Dear Sir/Madam,
>
> I am writing to express my dissatisfaction with the service I have received in relation to my brown bin at 9 Cloonmore Drive, Limerick.
>
> My brown bin was not collected on four consecutive scheduled dates: 5 November, 19 November, 3 December and 17 December. On each occasion, the bin was placed at the kerb the night before. My neighbours' bins were collected as normal.
>
> I contacted your office by phone on 20 November and again on 4 December. On both occasions I was assured that the issue would be resolved. Despite this, I was charged €6.50 for each of the missed collections, totalling €26.
>
> I would like to request the following:
>
> - A refund of €26
> - Collection of the full bin before the next scheduled date of 14 January
> - An explanation of why my bin is being missed
>
> I look forward to your prompt response.
>
> Yours faithfully,
> Noreen Hickey

**The style note made from three of their messages**

> - Start: "Hi" and the first name, adding who you are if needed; with family just what you call them. Sometimes sign your first name, otherwise stop after the last point.
> - Length: short sentences, about three to six to a message, straight to the point.
> - Words: "either way", "cos", "I'll", "Don't".
> - Asking: a plain question ("does that matter") or a light suggestion ("you might check it"). Offer to do the job yourself.
> - Family and others: with family, direct and caring ("Don't be walking down", "Be honest"); with others, friendly, brief and softer.
> - Sureness: say what you saw, and mark a guess with "Probably".
> - Never: formal phrases, a "please" for show, or a long lead-in.

Ask first, with the style note: it asked nothing, because the draft had all the facts.

**Ask first, with the style note, wrote**

> Subject: Brown bin missed four times, account 40718
>
> Hi,
>
> My brown bin at 9 Cloonmore Drive, Limerick wasn't collected on 5 November, 19 November, 3 December or 17 December. I had it out at the kerb the night before each time. The neighbours' bins were collected as normal.
>
> I rang you on 20 November and again on 4 December, and both times I was told it would be sorted. I've still been charged €6.50 for each missed collection, €26 in total.
>
> I'd like the €26 refunded and the full bin collected before the next date, 14 January. Can you also tell me why it's being missed?
>
> Noreen Hickey

Ask first, without it: it asked nothing, because the draft had all the facts.

**Ask first, without it, wrote**

> Subject: Brown bin missed four times, account 40718
>
> Hello,
>
> My brown bin at 9 Cloonmore Drive, Limerick, wasn't collected on 5 November, 19 November, 3 December or 17 December. I had it out at the kerb the night before every time. My neighbours' bins were collected as normal.
>
> I rang your office on 20 November and again on 4 December. Both times I was told it would be sorted. It wasn't, and I've been charged €6.50 for each of the four missed collections, €26 altogether.
>
> Please:
> - refund the €26
> - collect the full bin before the next scheduled date, 14 January
> - tell me why my bin keeps being missed
>
> I'd appreciate a quick reply.
>
> Noreen Hickey

**Aboudjem's**

> Subject: Brown bin missed four times, account 40718
>
> Hello,
>
> My brown bin at 9 Cloonmore Drive, Limerick, has been missed on four collection days in a row: 5 November, 19 November, 3 December and 17 December. I had it out at the kerb the night before every time. My neighbours' bins were collected as normal.
>
> I rang your office on 20 November and again on 4 December, and both times I was told it would be sorted. It wasn't. I've also been charged €6.50 for each of the missed collections, €26 in total.
>
> Please:
>
> - refund the €26
> - collect the full bin before the next scheduled date, 14 January
> - tell me why my bin keeps being missed
>
> I'd appreciate a quick reply.
>
> Noreen Hickey

### 3. this is for my old mate Gethin, we worked together donkeys years, can you make it sound like me and not a get well card from the bank

**AI draft**

> Hi Gethin,
>
> I hope you're doing well and recovering comfortably after your hip operation! I just wanted to reach out and let you know that I've been thinking of you.
>
> I know that recovery can be a challenging journey, but you're one of the strongest people I know, and I have no doubt you'll be back on your feet in no time. Remember to take things one day at a time and be patient with yourself.
>
> If there's anything at all you need, whether it's help around the house, some shopping, or simply a friendly chat, please don't hesitate to let me know. I'm always here for you.
>
> I'd love to come and see you soon, once you're feeling up to visitors. It would be wonderful to catch up properly!
>
> Sending you my very best wishes for a speedy recovery.
>
> Take care,
> Alun

**The style note made from three of their messages**

> - Start: "alright" or "hello" and the name, or just the name; say who you are if needed. No sign-off.
> - Length: long, talking sentences strung together with commas, often the whole message in one.
> - Words: "I had a look", "I checked it", "if that's ok with you", "typical", "don't".
> - Asking: say it straight ("don't put ...", "don't tell anyone"); with a customer, give price and day, then "if that's ok with you".
> - Work and family: with a customer, "Mr" and clear terms; with family and friends, dry teasing and small stories.
> - Sureness: confident about your own work, with the reason; "about" when a price is not exact.
> - Never: sales talk, formal closings or fancy words.

**Ask first, with the style note, asked**

> 1. Your draft offers Gethin any help he needs. What can you actually do for him while he is recovering?
> 2. It says it would be good to catch up properly. What have you got to tell him when you see him?
>
> Short answers are fine, and you can say skip.

**Answer**

> 1. walk the dog, Bess, Monday Wednesday Friday till hes right, Marian cant with her wrist, and I have mended the old radio for him so Ill bring it
> 2. not a lot, only that Clive and Big Norman from the depot have been asking after him

**Ask first, with the style note, wrote**

> alright Gethin, hope you're getting on ok after the hip op, I'll walk Bess for you Monday, Wednesday and Friday till you're right, seeing as Marian can't with her wrist, and I've mended the old radio for you so I'll bring that with me, not a lot else to tell you, only that Clive and Big Norman from the depot have been asking after you

**Ask first, without it, asked**

> 1. Your draft offers Gethin help with anything at all. What can you actually do for him?
> 2. Your draft doesn't mention your years of working together. What is one thing from back then that you two still laugh about?
>
> Short answers are fine, and you can say skip.

**Answer**

> 1. I can walk Bess for him, Mondays Wednesdays and Fridays till hes right, Marians wrist is bad and the dog pulls, and I have mended his radio so I can bring that round
> 2. skip that one, cant think of one now

**Ask first, without it, wrote**

> Hi Gethin,
>
> How's the hip? I've been thinking about you.
>
> I can walk Bess for you Mondays, Wednesdays and Fridays till you're right. I've mended your radio too, so I can bring that round.
>
> You're one of the toughest people I know, so I reckon you'll be back on your feet before long. Just don't rush it.
>
> If you need some shopping or a job doing round the house, or you just fancy a natter, tell me. And when you're up to visitors, I'd love a proper catch-up.
>
> Alun

**Aboudjem's**

> Gethin,
>
> How's the new hip? You've been on my mind since the op.
>
> I know getting over it can be a slog. You're as tough as anyone I know and I reckon you'll be up and about before long, but don't go rushing it. One day at a time.
>
> If you need anything, say. Bit of shopping, jobs round the house, or just someone to natter to. I mean it.
>
> And when you're up to visitors I want to come round and have a proper catch-up. Let me know when.
>
> Alun

### 4. Rewrite this notice pls. It goes on the society WhatsApp group and the board near the gate, for all 48 flats, lots of older people read it.

**AI draft**

> 📢 Important Notice: Pest Control Treatment
>
> Dear Residents,
>
> We are pleased to inform you that pest control treatment for cockroaches will be carried out in all flats as per the following schedule:
>
> - **A Wing:** Saturday, 23 January, 10 am to 2 pm
> - **B Wing:** Sunday, 24 January, 10 am to 2 pm
>
> **Before the treatment:**
> - Empty the cabinet under the kitchen sink
> - Cover or put away all food and utensils
> - Ensure that someone is at home to open the door
>
> **After the treatment:**
> - Do not mop the kitchen floor for 24 hours
> - Keep children and pets away from the treated areas for 4 hours
>
> The treatment is gel and spray, and takes around 15 minutes per flat. There is no charge, as the cost is covered by the society's maintenance fund.
>
> If you will not be at home, please leave your key with Sneha, B-304, by Friday evening.
>
> Your cooperation is highly appreciated.
>
> Regards,
> Managing Committee

**The style note made from three of their messages**

> - Start: "hey" with a friend, "Hello sir, this is ..." when formal, just what you call them with family. End with "Thank you" when formal; otherwise no sign-off.
> - Length: short sentences, several quick points in one message.
> - Words: "pls" (friends and family), "no rush", "i think", "i checked", "today itself".
> - Asking: friends and family, "pls" and a light touch; formal, a direct question ("is any document missing from my side?") plus an offer to act.
> - Friends and formal: casual, lower case and joking with friends; complete and courteous when formal.
> - Sureness: definite about what you checked; "i think" when not certain.
> - Never: long explanations or flowery politeness.

Ask first, with the style note: it asked nothing, because the draft had all the facts.

**Ask first, with the style note, wrote**

> Pest control for cockroaches, all flats
>
> Hello everyone,
>
> Pest control for cockroaches will be done in all flats on these days:
>
> A Wing: Saturday, 23 January, 10 am to 2 pm
> B Wing: Sunday, 24 January, 10 am to 2 pm
>
> It is gel and spray, and takes about 15 minutes per flat. You do not have to pay anything. The cost comes from the society's maintenance fund.
>
> Before they come:
> - Empty the cabinet under the kitchen sink.
> - Cover or put away all food and utensils.
> - Make sure someone is at home to open the door.
>
> If you will not be at home, please leave your key with Sneha, B-304, by Friday evening, 22 January.
>
> After the treatment:
> - Do not mop the kitchen floor for 24 hours.
> - Keep children and pets away from the treated areas for 4 hours.
>
> Thank you,
> Managing Committee

Ask first, without it: it asked nothing, because the draft had all the facts.

**Ask first, without it, wrote**

> Cockroach pest control: 23 and 24 January
>
> Dear residents,
>
> Pest control for cockroaches will be done in all flats.
>
> A Wing: Saturday, 23 January, 10 am to 2 pm
> B Wing: Sunday, 24 January, 10 am to 2 pm
>
> It takes about 15 minutes per flat, using gel and spray. You do not have to pay anything. The society's maintenance fund covers the cost.
>
> Before the treatment:
> - Empty the cupboard under the kitchen sink.
> - Cover or put away all food and utensils.
> - Make sure someone is at home to open the door. If nobody will be, leave your key with Sneha, B-304, by Friday evening, 22 January.
>
> After the treatment:
> - Do not mop the kitchen floor for 24 hours.
> - Keep children and pets away from the treated areas for 4 hours.
>
> Thank you,
> Managing Committee

**Aboudjem's**

> PEST CONTROL FOR COCKROACHES: ALL FLATS
>
> Dear residents,
>
> Pest control will treat every flat for cockroaches on these days:
>
> A Wing: Saturday 23 January, 10 am to 2 pm
> B Wing: Sunday 24 January, 10 am to 2 pm
>
> It takes about 15 minutes per flat. They will use gel and spray. You do not have to pay anything, as the society's maintenance fund covers it.
>
> BEFORE THEY COME
> - Empty the cupboard under the kitchen sink.
> - Cover or put away all food and utensils.
> - Make sure someone is at home to open the door.
>
> WILL YOU BE OUT?
> Leave your key with Sneha, B-304, by Friday evening, 22 January.
>
> AFTERWARDS
> - Do not mop the kitchen floor for 24 hours.
> - Keep children and pets away from the treated areas for 4 hours.
>
> Thank you,
> Managing Committee

### 5. Could you rewrite this so it sounds like an actual person? It's for the village Facebook page, mostly people who've never been to one of these.

**AI draft**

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

**The style note made from three of their messages**

> - Start: the name, "Hello" and the name plus who you are, or what you call a parent. No sign-off; end on the request or the practical upshot.
> - Length: three or four full sentences of medium length, neatly punctuated.
> - Words: "if I'm honest", "Is there any chance", "if that's easier", "I thought was fair"; everyday contractions.
> - Asking: a polite question, often with an offer that makes it easier for the other person.
> - Friends, family and others: dry jokes with friends and family; with someone more formal, courteous and still light.
> - Humour: wry asides, often in brackets, including at your own expense.
> - Sureness: honest and modest about wishes; plain about facts.
> - Never: gushing, pushing or stiff official wording.

**Ask first, with the style note, asked**

> 1. Your draft says a clothes swap is a way to save money. What does it cost to come?
> 2. It asks people to bring clothes they no longer wear. What rules are there about what they can bring?
> 3. It says everyone is welcome. What happens if someone turns up with nothing to swap?
>
> Short answers are fine, and you can say skip.

**Answer**

> 1. £2, cash only. It goes towards the hall's new cooker.
> 2. Up to ten things, clean and wearable. Coats, shoes and children's clothes are all fine, but no underwear (please).
> 3. They can still come, they'll get three tokens.

**Ask first, with the style note, wrote**

> Clothes swap at St Aidan's Hall, Saturday 20 February, 10am to 12 noon
>
> Never been to one? You bring clothes you no longer wear and take home something that's new to you.
>
> You can bring up to ten things, as long as they're clean and wearable. Coats, shoes and children's clothes are all fine, but no underwear (please). If you've nothing to swap, you can still come and you'll get three tokens.
>
> It's £2, cash only, and the money goes towards the hall's new cooker.

**Ask first, without it, asked**

> 1. Your draft doesn't say whether there is a charge. What does it cost to come?
> 2. Your draft asks people to bring clothes they no longer wear. What kind of clothes will you accept?
> 3. Your draft says people take home something new to them. How does choosing clothes work on the day?
>
> Short answers are fine, and you can say skip.

**Answer**

> 1. £2, cash only (it's for the hall's new cooker).
> 2. Anything clean and wearable, including coats, shoes and children's clothes. No underwear. Ten things at most.
> 3. You hand your things in at the door and get a token for each one. We brought tokens in because last time a woman filled two bin bags to sell online.

**Ask first, without it, wrote**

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

**Aboudjem's**

> Clothes swap at St Aidan's Hall
> Saturday 20 February, 10am to 12 noon
>
> Got clothes sitting in the wardrobe that you never wear? Bring them along and take home something that's new to you.
>
> If you've never been to a clothes swap, you're very welcome. Everyone is. It's a good way to clear some space, save a bit of money and keep clothes in use, and you'll get to see some neighbours while you're at it.
>
> Bring a friend if you like. Hope to see you there!
