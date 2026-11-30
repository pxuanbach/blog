---
slug: am-i-getting-dumber-my-experience-with-ai-dependence
title: "Am I Getting Dumber? My Experience with AI Dependence"
authors: [pxuanbach]
tags: [ai, llm, agents, critical thinking, workflow]
date: 2026-10-15T10:00
image: /img/14_am-i-getting-dumber-my-experience-with-ai-dependence/featured.png
---

Hello, hello everyone!

AI / LLM / Agents are moving insanely fast, and they're producing a lot of cool stuff. CEOs go online and confidently announce they'll replace software engineers with AI, replace a whole department with AI, orchestrate 1000 agents running 24 hours a day to synthesize knowledge... Wow, that's great 👍 I really love what agents can do, but I think there's a lot of marketing behind those claims.

Honestly, I use them a lot too... in my daily work, in my research, etc. Essentially, my entire current job involves coordinating agents to accomplish tasks. But lately I've been asking myself: how is AI affecting *people*, and me in particular?

<!--truncate-->

*Disclaimer: This is the personal perspective of someone who uses AI every day. It is not a research paper or general advice.*

## Feeling "dull"

I noticed that the more I use AI, and the smarter and more convenient it gets, the more I (we) feel our own skills fading and going dull.

When I start on a problem, instead of thinking about it, I reach for ChatGPT and let it research and report back to me. Reading a polished report within a few minutes instead of spending hours on research feels so comfortable. But that's only instant convenience. Afterwards, I spend hours reading and fixing that report (and of course, I let AI do the fixing 😄).

When I run into a very long text... instead of reading it paragraph by paragraph, I ask AI to summarize it. Can't blame me, this is the era where text is generated "for free". And then I toss it over my shoulder. If someone suddenly asked me a question about it, the best I could do is say where I read it 🥲.

And it goes on... and on... until it hits the quota limit. I think this is the stage that can turn a normal person into an AI philosopher... "Everything is simple until it reaches the quota limit" =]]].

Btw, I'm lucky to have spent some time working in the software industry and to have my own point of view, so I'm not completely led around by AI. Maybe I can still save myself.

### Not just me

I started looking for talks about this, like "How to Stop AI from Killing Your Critical Thinking" by Advait Sarkar (TEDAI Vienna 2025). He describes how handing our thinking over to AI turns us into "middle managers for our own thoughts": all we do is assign tasks and approve results, while the thinking itself gets outsourced.

It turns out there are a few studies on this too (all still fairly small and new):

- **Microsoft Research + Carnegie Mellon (CHI 2025)** surveyed 319 knowledge workers. The more they *trusted AI*, the less critical thinking they reported; the more *confident they were in themselves*, the more critical thinking they reported. Note that this is self-reported data, not direct measurement. [[ref]](https://advait.org/files/lee_2025_ai_critical_thinking_survey.pdf)
- **Anthropic (01/2026)** ran an experiment with 52 software engineers (mostly junior) learning a new Python library (Trio), with or without AI assistance. The AI group scored 17 percentage points lower on the follow-up quiz (50% vs 67%), with the biggest gap on debugging questions, while completion time showed no statistically significant difference. What's interesting is that the result depended on *how* people used AI: those who delegated the coding entirely, gradually leaned on AI more and more, or let AI debug for them, all scored below 40%. Those who asked AI to explain concepts, or asked for explanations alongside the code, scored 65% or higher. These groups are tiny (4 to 7 people each), and the study can't establish a causal link between usage pattern and learning outcome. [[ref]](https://www.anthropic.com/research/AI-assistance-coding-skills)

## Some effects I've noticed

Feeling "dull" is only one part of it. The more I pay attention, the more I see AI affecting people in different ways.

### The illusion

Social media is full of "facts" about how people use AI these days, like "students are increasingly delusional about their abilities" or "random CEOs are increasingly delusional about their power". Honestly, I think there's some truth in it, because I've run into cases like that myself :v

A student came to an interview with a very impressive CV, a technical skills section full of keywords... but when I asked about any of them, he stumbled and couldn't answer. I even got the answer *"AI did everything, why worry, bro"*... so impressive!!!?!!

What made me think wasn't that he used AI. It's that he **didn't know what he didn't know**. AI produces results that look reasonable, so the feeling of "I can do this" comes way too easily, until the interview drags you back to reality.

To get good output from AI, you need to be a supervisor with real expertise, not someone fumbling around with AI in an area you don't understand yourself. Because to evaluate AI's output, you need the very knowledge that AI is doing for you. People with a foundation can use AI as a lever. If you don't have one yet, that lever can easily become a crutch: you may not realize what you're missing.

> People who are good at using AI will get even better. People who are "good" at using AI will get even more delusional.

There's also the phantom estimate. When AI builds a prototype in a few minutes, it's easy to assume the whole task will only take a few minutes. But the rest (edge cases, integration, review, testing, maintenance) doesn't disappear; it just doesn't show up in the first run. The result is skewed estimates: both for the person doing the work and for the person waiting on it.

### AI Dependence

When the reflex of opening a chat before thinking for yourself repeats often enough, it becomes a habit, and the line between "a useful tool" and "something I can't live without" starts to blur.

No need to look far: my friends and colleagues are gradually switching their catchphrase from "let me look into it first" to "let me ask ChatGPT" when facing an unclear problem.

This is being studied too. A group of authors in China built a full-fledged "AI dependence" scale for university students (published in Frontiers in Psychology), defining it as "a persistent pattern of excessive reliance on AI tools for academic purposes", and drawing in part on behavioral addiction theory, meaning loss of control and continued use despite negative consequences. Note that the subjects are students, not working professionals, but the way they frame the problem is quite close to what I'm describing. [[ref]](https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2025.1725393/full)

Then there's the "Your Brain on ChatGPT" study from MIT Media Lab (2025, 54 people writing essays with ChatGPT, with a search engine, or with no tools). It shows a few results that look a lot like my experience above: the ChatGPT group had the weakest brain connectivity on EEG, had trouble quoting their own essays, and rated their sense of "ownership" over the essay the lowest. Note that this is a preprint, not peer-reviewed, and only 18 people took part in the final session. [[ref]](https://arxiv.org/abs/2506.08872)

> Don't outsource your thinking (your brain) to AI.

## How I keep myself from going "dull"

No formula yet; these are just things I'm trying:

1. **Think first, ask later.** Write down your own approach (even just a few lines) before asking AI. Then compare: where does AI differ from you, and who's right?
2. **Ask "why" instead of "write it for me".** Use AI to understand, not just to generate code. This is close to the group that asked to understand concepts in Anthropic's study, the group with much higher scores (though the study couldn't prove causality).
3. **Re-describe the problem yourself.** Sometimes I explain the problem again in my own words to see whether AI is drifting off course. It's useful because it keeps my ability to describe problems sharp. For an LLM to grasp every aspect (order, importance, clarity), you need a mix of phrasing, how you organize sentences/words, and how you present it, a.k.a. prompt engineering.
4. **Write my checklist for the result.** Instead of expecting AI to nail my intent or return something truly "Wow", I set up a checklist to verify the output after AI finishes. Sometimes it's a list of questions like "If/In ..., does sth A lead to sth B?"

## Conclusion

Back to the question at the start: am I getting dumber? I don't think so. But I'm getting **dull**. The foundational knowledge is still there; the thinking reflexes are what's wearing down: researching by myself, reading carefully, digging deep into a problem. It's like a knife that hasn't been sharpened in a long time: not because the knife is bad, but because nobody has bothered to sharpen it.

AI doesn't make us dull by itself. But **handing everything over without thinking for ourselves** can. The more powerful the tool, the more expensive laziness becomes, because the tool hides that laziness so well.

So instead of asking "should I use AI?", I think the better question is: **which parts of the thinking process am I willing to hand off, and which parts must I keep?** For me, those are understanding the problem, asking questions, and evaluating results. AI is welcome to help with the rest.

## References

- Sarkar, A. [How to stop AI from killing your critical thinking](https://www.ted.com/talks/advait_sarkar_how_to_stop_ai_from_killing_your_critical_thinking) (TEDAI Vienna, 2025)
- Lee, H.-P. et al. [The Impact of Generative AI on Critical Thinking](https://advait.org/files/lee_2025_ai_critical_thinking_survey.pdf) (CHI '25), DOI 10.1145/3706598.3713778
- Anthropic. [How AI assistance impacts the formation of coding skills](https://www.anthropic.com/research/AI-assistance-coding-skills) (01/2026)
- Wu, H., Ni, H., Luo, W., Wu, T. [Development and validation of the AI dependence scale for Chinese undergraduates and a preliminary exploration](https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2025.1725393/full) (Frontiers in Psychology, Vol. 16, 2025; published Jan 2026)
- Kosmyna, N. et al. [Your Brain on ChatGPT: Accumulation of Cognitive Debt when Using an AI Assistant for Essay Writing Task](https://arxiv.org/abs/2506.08872) (MIT Media Lab, 2025, preprint)
