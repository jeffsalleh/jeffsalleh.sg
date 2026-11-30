---
title: "What crisis volunteers asked me about AI"
description: "At a SUSS guest lecture, crisis volunteers asked about AI vendors, data leaks, sovereignty, fakes and AI checking AI. My answers, and the language gap that hit home."
date: 2026-11-30
tags: ["technology", "ai", "speaking"]
image: "/images/what-crisis-volunteers-asked-me-about-ai-hero.png"
draft: false
---

The first thing to fail on Thursday was the technology, in a talk about technology disruption. Am I the only one who finds that funny? The HDMI cable wouldn't hold a signal until the venue swapped it, a few minutes in. I couldn't have asked for a better opening. It meant a longer introduction of myself, and questions from the room became the start of the conversation.

I was at SUSS as a guest lecturer for Crisis Management and Essential Services, speaking to community volunteers from the [Rahmatan Lil Alamin Foundation (RLAF)](https://rlafoundation.org.sg/) who support people in a crisis: new volunteers, seasoned ones and team leads. My brief was the technology, to complement the course modules. That meant how AI is changing crisis communication, where it fails, and how to build for the day it does.

The questions they asked taught me that human-centric concerns are still integral to any technology presentation. Here they are, with the answers I gave and a few I've had time to sharpen since.

## What landed, and what didn't

Stories landed. A school in Nepal got 900 students to high ground with 13 minutes' warning, because a staff member ran into a classroom shouting that water was coming. A telco outage in Singapore cut calls to 995. Hackers pushed supermarket fridges in France up to 50 degrees. Every time I told a story like that, the room leaned in.

How AI works under the covers caught their attention too, even told briefly. So did where the technology is going, and the disruptions and opportunities it will bring.

The tour of technologies didn't land. I had a slide that walked through AI, satellite internet, mesh radio, low-cost computers, open source and batteries, each with its upside and downside. It was accurate, and nobody remembered it. Next time I'll need to tell them as stories.

## The gap that hit home: language

The point that resonated most was language. These volunteers work across Southeast Asia, in Malay, Chinese, Tamil, Bahasa Indonesia, Thai, Tagalog and more, and often in a local dialect on top of that.

AI is weakest exactly there, for a simple reason: it learns from text, and the web is lopsided. About half of all websites are in [English](https://w3techs.com/technologies/cross/content_language/ranking); [Malay is under 0.1%](https://w3techs.com/technologies/breakdown/cl-ms-/site_element). Less text means weaker translations. In a crisis that costs more than style. A [2026 study across more than 32 languages](https://arxiv.org/html/2602.13452v1) found machine translation often lost the urgency of an emergency message. "Evacuate now" can come out as "please consider leaving".

What I suggested:

- A fluent speaker who knows the local colloquialisms signs off every language before it goes out, every time.
- As a quick check, translate the message back into English. If "immediately" has disappeared, it has disappeared from the translation too. Back-translation flags problems, but it doesn't prove a translation is right.
- Prepare the translations before the crisis, when there's time to get them right.

## Questions from the floor

### Do the closed-source AI vendors share information?

This came up as a trust question: if we put something into one of these tools, who else sees it? The honest answer is that it depends on the tool and its settings, and the defaults aren't in your favour. A [2025 Stanford study](https://arxiv.org/abs/2509.05382) of the privacy policies of six major AI developers found that all of them appear to use users' chats to train their models by default, and some keep those chats indefinitely. Organisation plans and settings often change this, so read the terms of the tool your organisation actually uses. If the data must never leave your control, open models you run yourself are an option. They come with their own costs: you have to host them, secure them and keep them updated.

### How do we keep sensitive data from leaking during a disaster?

A crisis is when people take shortcuts. Someone pastes a client list into a public chatbot to "just format it quickly", and that data has left the building. My rules of thumb:

- Never paste names, NRIC numbers or health details into a public AI tool. Personal data protection is core, and in Singapore that means the PDPA.
- Use only the tools your organisation has approved, and strip identifying details when in doubt.
- Decide before the crisis who can see what, so nobody has to improvise at 2 am.

### What about governance and data sovereignty?

The practical questions to ask are: where is the data stored and processed, who can access it, and whose laws apply?

On that last one, I shared how big technology companies tend to be set up: where local law differs from the company's global policies, local law comes first. That's how the company I work for operates, and I'm sure many other large providers do the same. So ask any vendor which country's laws cover your data.

For how much human control AI needs, Singapore has written it down. The [Model AI Governance Framework](https://www.pdpc.gov.sg/help-and-resources/2020/04/responsible-ai-made-easy-for-organisations) sets the level of human involvement by how severe and how likely the harm is:

- **Human in the loop:** a person makes the final decision. This is for anything public, hard to undo or sent to vulnerable people.
- **Human over the loop:** the AI acts while a person supervises and can step in. This suits high-volume, lower-stakes work like sorting incoming messages.
- **Human out of the loop:** the AI decides alone. This is only for low-harm tasks that are easy to undo.

The [2026 framework for AI agents](https://www.imda.gov.sg/assets/63438074-73f6-4dcc-a281-030f42642cf4.pdf) adds four dimensions:

- bound the risks upfront by limiting what agents can reach
- keep humans meaningfully accountable, with approval for high-stakes or irreversible actions
- put technical controls in place
- make sure users know what the agent can do

And a person who clicks "approve" on a fluent draft without reading it isn't really in control.

### Is there a practical way to spot fakes?

Not by ear or by eye, sadly. In 2023, [Microsoft researchers](https://www.engadget.com/microsofts-vall-e-ai-can-simulate-any-persons-voice-from-a-short-audio-sample-112520213.html) showed a voice could be cloned from a three-second clip, so one voice note in a community chat group is enough. In a [UCL study](https://doi.org/10.1371/journal.pone.0285333), listeners missed more than a quarter of fake speech, and training barely helped. Detection tools give a likelihood, not proof, and every time a file is forwarded it is compressed and loses the clues they look for.

So flip the problem, the way security engineers do: instead of trying to spot fakes, make the real thing easy to check.

- **Check the source, not the content.** [SIFT](https://hapgood.us/2019/06/19/sift-the-four-moves/) takes about 30 seconds: stop, investigate the source, find better coverage, and trace the claim to the original.
- **Use channels people can verify.** In Singapore, organisations that send SMS under a name must register it with IMDA, and [unregistered names are marked "Likely-SCAM"](https://imda.gov.sg/Content-and-News/Press-Releases-and-Speeches/Press-Releases/2023/Enhanced-measures-against-scam-SMS). If your organisation sends SMS alerts, register its sender ID.
- **Sign what you publish.** [Content Credentials](https://opensource.contentauthenticity.org/docs/faqs) attach a signed record of who made a photo or video and how it was edited. Screenshots and many platforms strip them, so they help but they aren't the whole answer.
- **Announce one official channel before the crisis,** so people know where to check when a rumour starts.

### Can we use AI to check AI?

Yes, as a second pair of eyes, and the labs already do a version of this: [some train models using AI feedback](https://arxiv.org/abs/2212.08073) judged against a written set of principles. In practice, a second model can check a draft against the approved facts and flag anything it can't find there. But models trained in similar ways can share the same blind spots, and two fluent answers agreeing doesn't make them right. For anything high-stakes, AI checking AI is a filter before the human check, not a replacement for it.

## From fake voices to AI talking to AI

We didn't get this far on Thursday, but it follows on from the question about fakes, so here it is. Earlier this year I ran a workshop for local religious scholars and counsellors, and I cloned my own voice in front of them. A short recording of my real voice and a few minutes on a voice tool's entry-level paid plan were enough. The clone then said things I had never said. If it's that easy with my voice, it's that easy with anyone's.

That's AI pretending to be a person. With AI agents, the AI that acts rather than just writes, the next step is AI talking to AI. [GibberLink](https://elevenlabs.io/blog/what-happens-when-two-ai-voice-assistants-have-a-conversation) is a demo two developers built at an ElevenLabs hackathon in London in early 2025. In it, two AI voice assistants start a phone call about a hotel booking in English. When they realise they're both AI, they switch to a burst of beeps and tones that no person can follow.

It's worth being precise about what happened, because the real story is more useful than the myth. The agents didn't invent a language. Their creators [prompted them to switch](https://community.openai.com/t/gibberlink-more-efficient-ai-communications/1128907/18) if they recognised another AI, and the sound protocol, ggwave, works much like the dial-up modems of the 1980s.

So the lesson isn't that machines are secretly inventing languages. People can now build AI agents that talk to each other on channels no human can follow, and whether that happens is a design choice somebody makes. In a crisis, that is exactly the kind of choice that needs a person in charge, checkpoints for anything high-stakes, and a log of what went out.

## Where communities can lead

I ended on the point I most wanted the room to take home: there is still a lot to work out, and communities shouldn't wait for vendors or governments to work it out for them.

A volunteer organisation knows its own problems better than anyone. It can pick a few specific ones, such as reaching clients who don't use smartphones, translating notices into dialects, or keeping track of who has been checked on. Then, for each one, it can ask three things:

1. Does AI make the work faster, cheaper or better?
2. Where are the boundaries, the places it shouldn't be used?
3. What are the open questions about why it can't be used there yet?

That third list matters as much as the first. Writing down why something isn't ready yet is how a community sets the standard, rather than inheriting one.

I left the floor open for the volunteers to choose an area they care about, and I offered to sit down with them and brainstorm. That offer stands. If your community group is working through the same questions, I'd be glad to hear from you too.

As I told the room at the start, and again at the end: in a crisis, trust is infrastructure. AI can help us build more of it, as long as a person stays in charge of every message.

Thank you to SUSS for the invitation, and to the RLAF volunteers for questions I am still thinking about.

## Sources

- [Share of websites by language](https://w3techs.com/technologies/cross/content_language/ranking) and [Malay](https://w3techs.com/technologies/breakdown/cl-ms-/site_element), W3Techs
- [Translation and urgency across 32+ languages](https://arxiv.org/html/2602.13452v1), George Mason University (2026)
- [AI developers' chat data and privacy policies](https://arxiv.org/abs/2509.05382), King et al., Stanford (2025)
- [Model AI Governance Framework](https://www.pdpc.gov.sg/help-and-resources/2020/04/responsible-ai-made-easy-for-organisations), PDPC (2020)
- [Model AI Governance Framework for Agentic AI](https://www.imda.gov.sg/assets/63438074-73f6-4dcc-a281-030f42642cf4.pdf), IMDA (2026)
- [Voice cloning from three seconds](https://www.engadget.com/microsofts-vall-e-ai-can-simulate-any-persons-voice-from-a-short-audio-sample-112520213.html), Engadget on Microsoft's VALL-E (2023)
- [Humans detecting deepfake speech](https://doi.org/10.1371/journal.pone.0285333), Mai et al., PLOS ONE (2023)
- [SIFT](https://hapgood.us/2019/06/19/sift-the-four-moves/), Mike Caulfield
- [SMS Sender ID Registry](https://imda.gov.sg/Content-and-News/Press-Releases-and-Speeches/Press-Releases/2023/Enhanced-measures-against-scam-SMS), IMDA (2023)
- [Content Credentials FAQ](https://opensource.contentauthenticity.org/docs/faqs), Content Authenticity Initiative
- [Constitutional AI](https://arxiv.org/abs/2212.08073), Bai et al. (2022)
- [GibberLink](https://elevenlabs.io/blog/what-happens-when-two-ai-voice-assistants-have-a-conversation), ElevenLabs, and [the creators' answers](https://community.openai.com/t/gibberlink-more-efficient-ai-communications/1128907/18)
- Nepal school timeline: [DT Next](https://www.dtnext.in/edit/collapsing-glaciers-ai-alerts-can-savehimalayan-lives)

*Views are my own.*
