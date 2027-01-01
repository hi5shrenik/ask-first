# Test results

Everything here is from 1 January 2027. The pass marks were fixed before any text was written: at least 0.30 ahead of Aboudjem's humanizer overall, and no serious slip.

**How it worked.** One AI agent invented five people, what each of them knew, and the draft a chatbot would have given them. Two of the five drafts already had all the facts. A second agent used ask-first. A third used Aboudjem's skill and was free to ask questions, but asked none. A fourth used Aboudjem's skill with our questions and the answers. Two judges and a fact checker then saw the texts in mixed order with no names.

"Overall" is the average of human, real, clear and professional.

## Draft 1: failed

| | Overall | Voice | First choice | Serious slips |
|---|---|---|---|---|
| Ask first, draft 1 | 7.89 | 6.45 | 1 of 10 | 1 |
| Aboudjem's | 6.61 | 5.70 | 0 of 10 | 0 |
| Aboudjem's with the answers | 8.36 | 7.45 | 9 of 10 | 1 |

It told a brother about rows at home that the sender had mentioned in an answer. It also had extra writing rules of our own, and they made the texts worse. Draft 2 has the privacy step and none of those rules.

## Draft 2, the version in this repo: passed

| | Human | Real | Clear | Professional | Overall | Voice | First choice | Serious slips |
|---|---|---|---|---|---|---|---|---|
| Ask first | 8.05 | 8.55 | 8.85 | 8.60 | 8.51 | 7.65 | 4 of 10 | 0 |
| Aboudjem's | 6.30 | 5.85 | 6.45 | 6.60 | 6.30 | 6.05 | 0 of 10 | 0 |
| Aboudjem's with the answers | 8.45 | 8.70 | 8.55 | 8.35 | 8.51 | 8.10 | 6 of 10 | 1 |

The fact checker also listed small differences: 9 for ask-first, 4 for Aboudjem's and 14 for Aboudjem's with the answers.

**Limits.** Five texts, one writing model (Claude Sonnet), two AI judges (Claude Opus). The judges did not see the original drafts. Claude helped to write the skill and ran the test. No people have judged it yet.

## The texts of draft 2's test

### 1. Can you make this sound less like a hotel chain? It's an email to Declan Furlong, who booked a room with me for February, telling him I have to cancel.

**AI draft**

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

**Ask-first asked**

> A few things would help me make this sound like you:
>
> 1. "Unforeseen ceiling damage": what happened to the ceiling?
> 2. "You will receive a full refund": when will Declan get it?
> 3. "I truly hope we will have the opportunity to welcome you in the future": is there anything you can offer Declan instead, either other dates or somewhere else to stay?
>
> Short answers are fine, and you can say skip.

**Answer**

> 1. the roof leaked tuesday and part of the ceiling came down in his room. I'd seen a damp patch there in November to be honest with you and never got the roof looked at, so unforeseen is a bit rich
> 2. I'm doing it today, the full 240 back on his card. 3 to 5 working days I think but don't hold me to it
> 3. my friend Bríd Moran has a B&B two miles nearer the town, she's holding a double for him till Thursday the 14th of January. Sea view, a shower but no bath, €130 a night

**Ask first**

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

**Aboudjem's**

> Subject: I have to cancel your February booking
>
> Dear Declan,
>
> I'm sorry to be writing with bad news. I have to cancel your booking for February. The ceiling in your room is damaged, and it's just not in a state to put anyone into, and I won't take chances with a guest's safety.
>
> You'll get back everything you've paid.
>
> I know this is a real nuisance for you, and I'm sorry for it. Thank you for choosing to stay with me. I do hope you'll come another time, and if there's anything you want to ask, just ask me.
>
> Mind yourself,
> Noreen

**Aboudjem's with the answers**

> Subject: I've had to cancel your February booking
>
> Dear Declan,
>
> I've bad news, I'm afraid. I have to cancel your February booking.
>
> The roof leaked on Tuesday and part of the ceiling came down in your room. I can't honestly call it unforeseen. I'd seen a damp patch there in November and never got the roof looked at. I'm very sorry.
>
> I'm refunding the full €240 to your card today. I think it takes 3 to 5 working days to show, but don't hold me to that.
>
> I don't want to leave you stuck, so here's what I can offer. My friend Bríd Moran has a B&B two miles nearer the town, and she's holding a double for you until Thursday 14 January. It's €130 a night, with a sea view and a shower (no bath). If you'd like it, let me know before then and I'll put you in touch with her.
>
> Noreen


### 2. This is my complaint to the bus company, Nilgiri Star Travels, for their customer care email. Please rewrite it so that someone there actually reads it and acts.

**AI draft**

> Subject: Formal Complaint Regarding Unsatisfactory Service – Booking NS48213
>
> Dear Sir/Madam,
>
> I am writing to express my deep dissatisfaction with the service I received on your Chennai to Coimbatore sleeper bus on the night of Friday 4 December 2026 (booking NS48213, berths L7 and L8).
>
> Although our tickets were booked to Gandhipuram, my 67-year-old mother and I were dropped on the bypass at Neelambur at 4.40 am. The conductor stated that the bus was running late for its next trip. This was both inconvenient and deeply concerning. We were subsequently forced to pay ₹600 for an auto to Gandhipuram.
>
> Furthermore, I called your helpline on 9 December and 16 December. On both occasions, I was merely told that my complaint had been "noted".
>
> I therefore request a refund of the ₹600 auto fare and a written explanation of why we were not taken to our stop. I trust that you will treat this matter with the utmost urgency.
>
> Yours faithfully,
> Karthik Subramanian

**Ask-first asked**

> Your dates, booking number and amounts are already doing good work. Two lines still need something from you:
>
> 1. "I trust that you will treat this matter with the utmost urgency": by what date do you want the refund and the explanation?
> 2. "This was both inconvenient and deeply concerning": what happened after you were put down at Neelambur at 4.40 am?
>
> Short answers are fine, and you can say skip.

**Answer**

> 1. I have not decided any date, so skip
> 2. We took an auto to Gandhipuram, 600 rupees, I have the UPI payment for it. Honestly I had shouted at the conductor and called him an idiot, and my mother was more upset about that than anything else

**Ask first**

> Subject: Refund of ₹600 and explanation needed: booking NS48213, dropped at Neelambur instead of Gandhipuram
>
> Dear Sir/Madam,
>
> Booking NS48213, berths L7 and L8: your Chennai to Coimbatore sleeper bus on the night of Friday 4 December 2026.
>
> Our tickets were to Gandhipuram. Instead, my 67-year-old mother and I were put down on the bypass at Neelambur at 4.40 am. The conductor said the bus was running late for its next trip.
>
> We had to take an auto to Gandhipuram. It cost ₹600, which I paid by UPI, and I have the payment record.
>
> I called your helpline on 9 December and again on 16 December. Both times I was only told that my complaint had been "noted".
>
> Please do two things:
> 1. Refund the ₹600 auto fare.
> 2. Explain in writing why we were not taken to our stop.
>
> Yours faithfully,
> Karthik Subramanian

**Aboudjem's**

> Subject: Refund of ₹600 needed: dropped at Neelambur instead of Gandhipuram, booking NS48213
>
> Dear Sir/Madam,
>
> Please refund the ₹600 I had to spend on an auto, and explain in writing why your bus did not take us to our stop.
>
> My 67-year-old mother and I travelled on your Chennai to Coimbatore sleeper bus on the night of Friday 4 December 2026 (booking NS48213, berths L7 and L8). Our tickets were to Gandhipuram. Instead, we were dropped on the bypass at Neelambur at 4.40 am. The conductor said the bus was running late for its next trip.
>
> So your schedule was protected, and a 67-year-old woman was left on a bypass before dawn. We then had to pay ₹600 for an auto to Gandhipuram.
>
> I have already called your helpline twice, on 9 December and 16 December. Both times I was told only that my complaint had been "noted".
>
> Noting it is not enough. I need the ₹600 back and the written explanation.
>
> Yours faithfully,
> Karthik Subramanian

**Aboudjem's with the answers**

> Subject: Booking NS48213: please refund ₹600, dropped at Neelambur instead of Gandhipuram
>
> Dear Customer Care,
>
> Please refund the ₹600 I had to pay for an auto, and tell me in writing why my mother and I were not taken to our stop.
>
> We travelled on your Chennai to Coimbatore sleeper on the night of Friday 4 December 2026 (booking NS48213, berths L7 and L8). Our tickets were to Gandhipuram. At 4.40 am we were put down on the bypass at Neelambur. The conductor said the bus was running late for its next trip.
>
> My mother is 67. We took an auto to Gandhipuram, and I have the UPI record of the ₹600 payment, which I can send you.
>
> I have already called your helpline twice, on 9 December and 16 December. Both times I was only told that my complaint had been "noted". Noting it has not returned the money or explained anything, so please reply with both the refund and the reason.
>
> Yours faithfully,
> Karthik Subramanian


### 3. This is a message to my friend Annette, her husband died. I don't want it to sound like a card from a shop, can you redo it?

**AI draft**

> Dear Annette,
>
> I just wanted to reach out and say how deeply sorry I am for the loss of your beloved Colin in November. I can only imagine how incredibly difficult these past weeks must have been for you.
>
> I also want to apologise for not being in touch sooner. Please know that you have been in my thoughts constantly, even though I haven't said so.
>
> Colin was a truly special person who touched the lives of everyone around him, and his memory will live on in the hearts of all who knew him. Grief is a journey, and there is no right or wrong way to navigate it. Be gentle with yourself and take things one day at a time.
>
> Please remember that you are not alone. If there is anything at all you need, whether it's a listening ear or a shoulder to cry on, I am always here for you.
>
> Sending you all my love and strength,
> Gwen x

**Ask-first asked**

> I'm sorry about Colin. Two questions, so this sounds like you writing to Annette:
>
> 1. "Colin was a truly special person who touched the lives of everyone around him": what is one thing he did or said that you remember?
> 2. "If there is anything at all you need": what is something you could actually do for her, and when?
>
> Short answers are fine, and you can say skip.

**Answer**

> 1. oh the hard shoulder near Telford, 1998. My car died and he drove out and got it going in his good suit, on his way to a christening! Always called me Trouble
> 2. I don't work Tuesdays so I could drive over Tues 12 Jan with a lasagne. Stay an hour or all day, whichever she wants, and she doesn't have to answer

**Ask first**

> Dear Annette,
>
> I'm so sorry about Colin. And I'm sorry I've been so quiet since November, because you've been on my mind.
>
> I keep going back to that hard shoulder near Telford in 1998. My car had died, and out he drove and got it going, in his good suit, on his way to a christening! He always called me Trouble.
>
> I don't work Tuesdays, so I could drive over on Tuesday 12 January with a lasagne. I can stay an hour or all day, whichever you want. And you don't have to answer this.
>
> All my love,
> Gwen x

**Aboudjem's**

> Dear Annette,
>
> I'm so sorry about Colin.
>
> I'm sorry too that I've been so quiet since November. I've been thinking about you all the time, I just haven't said, which isn't much use to you, is it.
>
> I won't pretend I know what these weeks have been like. I don't suppose there's a right way to do any of it, so please don't be hard on yourself. One day at a time is plenty.
>
> If there's anything you need, tell me. And if you just want to talk, or have a cry, I'm here for that too. You're not on your own.
>
> Lots of love,
> Gwen x

**Aboudjem's with the answers**

> Dear Annette,
>
> I'm so sorry about Colin. And I'm sorry I've been so long getting in touch. I've been thinking about you and not saying it, which is no use to you at all.
>
> I keep going back to that hard shoulder near Telford in 1998. My car had died, and out he drove and got it going, in his good suit, on his way to a christening! He always called me Trouble.
>
> I don't work Tuesdays, so I could drive over on Tuesday 12 January with a lasagne. I can stay an hour or all day, whichever you want. And you don't have to answer this.
>
> Love,
> Gwen x


### 4. Please rewrite this notice about the lift for the residents of Birch Court. It's going up in the lobby and under every door.

**AI draft**

> IMPORTANT NOTICE: Temporary Lift Closure
>
> Dear Residents,
>
> Please be advised that the lift at Birch Court will be out of service from 8 am on Monday 1 February until 5 pm on Friday 12 February 2027. This essential work will see the installation of new doors and a new control panel, ensuring a safer and more reliable service for everyone.
>
> **Key Information:**
> - **Access:** Both staircases will remain open throughout.
> - **Parcels:** Deliveries can be left at the ground-floor office, open 9 am to 4 pm, Monday to Friday.
> - **Shopping assistance:** If you are unable to manage the stairs with your shopping, Tony, the caretaker, can carry it up at 10 am or 3 pm on weekdays. Please call 0116 496 0142 by Friday 29 January to arrange this.
> - **Large items:** Kindly avoid scheduling furniture deliveries during this period.
>
> We sincerely apologise for any inconvenience this may cause and greatly appreciate your patience and cooperation.
>
> Kind regards,
> Tony Marsh
> Caretaker, Birch Court

Ask-first asked nothing, because the draft had all the facts.

**Ask first**

> Lift closed from 1 to 12 February
>
> Dear residents,
>
> The lift at Birch Court will be out of service from 8 am on Monday 1 February until 5 pm on Friday 12 February 2027. It's getting new doors and a new control panel, which will make it safer and more reliable.
>
> Both staircases stay open the whole time.
>
> Shopping: if you can't manage it up the stairs, I can carry it up for you at 10 am or 3 pm on weekdays. Please ring 0116 496 0142 by Friday 29 January to arrange it.
>
> Parcels: deliveries can be left at the ground-floor office, which is open 9 am to 4 pm, Monday to Friday.
>
> Furniture and other large items: please don't book deliveries while the lift is off.
>
> Sorry for the trouble, and thank you for bearing with it.
>
> Tony Marsh
> Caretaker, Birch Court

**Aboudjem's**

> Lift closed from 1 to 12 February
>
> Dear residents,
>
> The lift at Birch Court will be out of service from 8 am on Monday 1 February until 5 pm on Friday 12 February 2027. It's having new doors and a new control panel fitted, which will make it safer and more reliable.
>
> Both staircases will stay open throughout.
>
> Shopping: if you can't manage the stairs with it, I can carry it up for you at 10 am or 3 pm on weekdays. Please call 0116 496 0142 by Friday 29 January to arrange this.
>
> Parcels: deliveries can be left at the ground-floor office, which is open 9 am to 4 pm, Monday to Friday.
>
> Large items: please don't book furniture deliveries for these dates.
>
> Sorry for the disruption, and thank you for bearing with it.
>
> Tony Marsh
> Caretaker, Birch Court

**Aboudjem's, second run**

> Lift out of service, 1 to 12 February
>
> Dear residents,
>
> The lift at Birch Court will be off from 8 am on Monday 1 February until 5 pm on Friday 12 February 2027. It's getting new doors and a new control panel, which should make it safer and more reliable.
>
> Both staircases stay open the whole time.
>
> Can't manage your shopping on the stairs? I can carry it up for you at 10 am or 3 pm on weekdays. Please ring 0116 496 0142 by Friday 29 January to arrange it.
>
> Parcels can be left at the ground-floor office, which is open 9 am to 4 pm, Monday to Friday.
>
> Please don't book furniture or other large deliveries for those dates.
>
> Sorry for the trouble, and thank you for bearing with it.
>
> Tony Marsh
> Caretaker, Birch Court


### 5. Please rewrite this post inviting people to my bird walk. It is for our housing society's WhatsApp group and the neighbourhood Facebook page.

**AI draft**

> 🌿 Calling All Nature Lovers! 🐦
>
> Are you looking for the perfect way to escape the hustle and bustle of city life? Look no further! Join us for a magical Sunday morning bird walk at Ambevadi Lake on 10 January!
>
> Whether you're a seasoned birdwatcher or a complete beginner, this is your chance to reconnect with nature, discover fascinating feathered friends and meet like-minded people from our vibrant community.
>
> ✨ What to expect:
> ✅ A refreshing morning stroll by the lake
> ✅ Beautiful birds in their natural habitat
> ✅ Great company and lasting memories
>
> Best of all, it's completely FREE, and no experience is needed!
>
> So grab your walking shoes, bring your friends and family, and let's explore the wonders on our doorstep together. Don't miss out on this unforgettable experience!
>
> 👉 Comment below or message me to join. See you there!
>
> – Meera
>
> #BirdWatching #NatureWalk #PuneDiaries #CommunityLove

**Ask-first asked**

> Three quick questions before I rewrite it:
>
> 1. "A magical Sunday morning bird walk at Ambevadi Lake": what time do you start, and where should people meet you?
> 2. "Beautiful birds in their natural habitat": which birds have you seen there yourself?
> 3. "No experience is needed": what should people bring, if anything?
>
> Short answers are fine, and you can say skip.

**Answer**

> 1. 6.30 am (yes, am, sorry). Small gate beside the temple
> 2. 31 kinds in one morning in December! Including a purple heron, very smug about that one
> 3. hmm haven't thought of a list. I have five spare pairs of binoculars to share, so nobody needs to go and buy any

**Ask first**

> Bird walk at Ambevadi Lake, Sunday 10 January
>
> We start at 6.30 am. Yes, am. Sorry.
>
> Meet me at the small gate beside the temple.
>
> If you think there's nothing much to see down there, I counted 31 kinds of bird in one morning in December! One was a purple heron, and I'm still very smug about it.
>
> It's free, and you don't need to know anything about birds. I have five spare pairs of binoculars to share, so please don't go and buy any. Wear shoes you can walk in, and bring family or friends if you like.
>
> Comment below or message me if you're coming.
>
> Meera

**Aboudjem's**

> Bird walk at Ambevadi Lake, Sunday 10 January
>
> I'm doing a bird walk by the lake on Sunday morning, and you're invited.
>
> You don't need to know a thing about birds. If you already do, lovely, come anyway. We'll have a stroll, look at whoever has turned up with feathers, and get to know a few people from around here.
>
> It's free. Wear your walking shoes, and bring friends or family if you like.
>
> Coming? Comment below or send me a message.
>
> Meera

**Aboudjem's with the answers**

> Sunday bird walk at Ambevadi Lake, 10 January
>
> We start at 6.30 am. Yes, am. Sorry.
>
> Meet me at the small gate beside the temple.
>
> One morning in December I counted 31 kinds of bird there, including a purple heron who was very smug about it. I can't promise the same number or the same attitude, but come and look with me.
>
> It's free, and you don't need to know anything about birds. I have five spare pairs of binoculars to share, so please don't go and buy any. Bring friends and family if you like.
>
> Comment below or message me if you're coming.
>
> Meera

