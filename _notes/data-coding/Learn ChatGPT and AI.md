---
title: Learn ChatGPT and AI
lang: en
category: data-coding
tags: [learn, chatgpt]
season: summer
created: 2023-03-10
updated: 2026-12-17
sources: Misc
---

# Introduction
## How does it work?
- It learns by analysing **large amounts** of text data using **deep learning algorithms and NLP techniques**. This allows it to recognise **patterns** and make accurate **predictions about the most likely next word or phrase in a sentence**, which helps it **generate informative responses** to questions and prompts.
- It's like autosuggestion in text messages but on steroids

## Why GPT?
The name "GPT" stands for *"Generative Pre-trained Transformer"* which refers to the architecture of the deep learning model used to train it.

The *Transformer* architecture is a type of neural network that is particularly well-suited to processing and generating natural language text. It uses self-attention mechanisms to weigh the importance of different parts of the input text, and can capture long-range dependencies between different parts of the text. Its parallelisable computations make it more efficient than previous architectures, and have enabled the development of large-scale language models like GPT-3.

The "*pre-trained*" part of the name refers to the fact that I am trained on large amounts of text data before being fine-tuned on specific tasks or domains. This pre-training allows me to develop a general understanding of language patterns and structures, which makes it easier for me to learn and perform well on specific language-related tasks.

Finally, the term "*generative*" in the name refers to my ability to generate new text based on the patterns and relationships I have learned from the pre-training data. This makes me particularly useful for tasks such as language translation, summarisation, and question-answering, where generating new text based on input data is a key part of the task.

# History

## The context
[Eva Nečasová](https://cz.linkedin.com/in/evanecasova) from [AI dětěm](https://aidetem.cz/) had an interesting thought that it's only logical that the society arrived where we are now. Since the dawn of times, people always wanted to note down and pass their knowledge further. It might have started in caves but we later moved to things like books, photos, and computers.

With the era of cloud storage and our civilisation producing tons of new information/data every second, our ability to grasp this all became limited. That's why we turn back to technology, i.e. AI, hoping it will help us understand the patterns of the world around us recorded in `1`s and `0`s.

## The shift in NLP history
There was an important shift in natural language processing (NLP) from *rule-based approaches* ("deterministic way") to *machine learning approaches* ("probabilistic way"), particularly deep learning approaches like neural networks.

Traditionally, NLP relied on rule-based methods that involved hand-crafting rules and grammars to parse and understand natural language. These rule-based methods were often limited in their ability to handle the complexity and variability of natural language.

The breakthrough in deep learning for NLP came with the development of the word embedding technique, which allowed models to represent words in a dense vector space and capture their semantic relationships. This approach was first introduced by `word2vec` in 2013 and later improved upon by models like FastText.

The word embedding approach allowed NLP models to learn from large amounts of text data and capture complex patterns and relationships between words. This represented a shift from rule-based methods to data-driven methods and was a key factor in the development of more powerful and flexible NLP models like the Transformer-based models used by GPT.

So in a way, there was a shift toward a brute force approach – the use of large amounts of data and the application of deep learning techniques to capture complex patterns in that data, as opposed to relying on hand-crafted rules and grammars.

## Czech mark
[Andrej Karpathy](<[Tomáš Mikolov](https://cs.wikipedia.org/wiki/Tom%C3%A1%C5%A1_Mikolov), a Czech computer scientist who studied in Brno, played a key role in developing the `word2vec` algorithm and also made significant contributions to the development of the GPT model.

His `word2vec` algorithm uses neural networks to create high-dimensional representations of words in a text corpus (word embedding) and has been widely influential in the field of natural language processing. He later extended that work by introducing `fastText`.

Mikolov was also a co-author of the original paper introducing the GPT model, and his work on language modelling and text generation has helped to push the boundaries of what is possible in this field.>)Andrej Karpathy
## Slovak mark
[Andrej Karpathy](https://en.wikipedia.org/wiki/Andrej_Karpathy) is a Slovak-born AI researcher known for his work in deep learning and neural networks. He earned his PhD from Stanford, focusing on computer vision and natural language processing, notably in image captioning.

Karpathy co-founded and contributed to OpenAI’s advancements in AI, including work on GPT models, before leading Tesla’s AI and Autopilot vision team. His work has influenced both AI research and self-driving technology.

## From `word2vec` to GPT
The *Transformer* architecture used by GPT models is better than the architecture used by `word2vec` because:
1. Is a deeper neural network that can learn more complex relationships between words
2. It can capture contextual information about words
3. It is designed to handle long sequences of text more effectively.

This makes it more powerful and flexible, and allows it to achieve better performance on a wide range of natural language processing tasks.

## GPT and beyond
![](../../../assets/files/gpt-history.png)

# Tools
## General
- [OpenAI Platform](https://platform.openai.com/): everything about OpenAI's models
- [Google AI Studio](https://aistudio.google.com/): playing around with Google's models
- [Ollama](https://ollama.com/): run large language models, locally
- [LMArena](https://lmarena.ai/leaderboard): compare the AI models
- [OpenRouter](https://openrouter.ai/): unified interface for LLMs
- [Sanctum](https://sanctum.ai/): run & interact with open-source LLMs locally
- [open-r1](https://github.com/huggingface/open-r1): fully open reproduction of [DeepSeek-R1](https://github.com/deepseek-ai/DeepSeek-R1)
- [open-webui](https://github.com/open-webui/open-webui) or [lobe-chat](https://github.com/lobehub/lobe-chat?tab=readme-ov-file): run & interact with any LLMs in a browser
- [awesome-gpt3](https://github.com/elyase/awesome-gpt3)
- [awesome-chatgpt-prompts](https://github.com/f/awesome-chatgpt-prompts)
- [How to use ChatGPT correctly](https://www.youtube.com/watch?v=cWil0mqdXRY)
- [How to Use AI to Do Stuff: An Opinionated Guide](https://www.oneusefulthing.org/p/how-to-use-ai-to-do-stuff-an-opinionated)
- [OpenAI’s 'Pay As You Go' Is the Best Way to Use ChatGPT](https://lifehacker.com/openai-s-pay-as-you-go-is-the-best-way-to-use-chatgpt-1850318349)
- [Prompt Advice from Rob Lennon](https://twitter.com/thatroblennon/status/1610316022174683136)
- [Prompt Injection via Gandalf](https://gandalf.lakera.ai/)
- [Future Tools](https://www.futuretools.io/): find the exact AI tool for your need
- [ej:aj](https://ejaj.cz/): Czech database of AI tools
- [BenCzechMark - Can your LLM Understand Czech?](https://huggingface.co/blog/benczechmark)
- [Advent of No-Code](https://www.adventofnocode.io/): advent calendar of AI no-code tools
- [poslední ping](https://blog.timutti.cz/): an experiment daily blog written by AI (in CS)
- [CrankGPT](https://crankgpt.com/): local human-powered AI, lol

## Text
- [ChatGPT](https://chatgpt.com/): needs no intro
- [Claude](https://claude.ai/): also needs no intro these days
- [Poe](https://poe.com/): universal AI messaging app, mostly for cloud and commercial models
- [LM Studio Bionic](https://lmstudio.ai/): local-first AI agent for open models, similar to what Poe does for commercial models
- [FlowGPT](https://flowgpt.com/): universal AI messaging app, more aimed at specific chat experiences
- [Koala](https://koala.sh/chat): and another chat but with free GPT 3.5
- [AI Text Classifier](https://platform.openai.com/ai-text-classifier): check if a piece of text was generated by AI
- [Sharly](https://www.sharly.ai/): chat with any documents
- [NotebookLM](https://notebooklm.google/): personalised AI research assistant powered by Google

## Search
- [ChatGPT Search](https://chromewebstore.google.com/detail/chatgpt-search/ejcfepkfckglbgocfkanmcdngdijcgld): searching within ChatGPT
- [Microsoft Copilot](https://copilot.microsoft.com/): searching with Bing & ChatGPT
- [Perplexity.ai](https://www.perplexity.ai/): searching with AI
- [Jina](https://search.jina.ai/): free alternative to Perplexity
- [You.com](https://you.com/): searching with AI
- [Consensus](https://consensus.app/): AI-powered academic search engine

## Image
- [GenAI Image Editing Showdown](https://genai-showdown.specr.net/image-editing)
- [Midjourney](https://www.midjourney.com/): create pictures
- [Stable Diffusion](https://stablediffusionweb.com/): text-to-image model
- [Illusion Diffusion](https://huggingface.co/spaces/AP123/IllusionDiffusion): generate illusion art with Stable Diffusion
- [Image Mixer](https://huggingface.co/spaces/lambdalabs/image-mixer-demo): mix images together through Stable Diffusion
- [Hotshot](https://hotshot.co/): create GIFs using AI
- [Krea](https://www.krea.ai/): image generation and enhancement
- [Pixelcut](https://www.pixelcut.ai/): resize images for free

## Video
- [Sora](https://openai.com/sora): text-to-video AI generation
- [Luma](https://lumalabs.ai/dream-machine): video generation; board, Sora-like
- [Pika](https://pika.art/): video generation; short clips, Sora-like
- [Runway](https://runwayml.com/): text and image processing and generation; based on given pics
- [Kling](https://klingai.com/): image-to-video and more; Chinese
- [Creative Reality](https://studio.d-id.com/): image-to-video generation; simple, avatars
- [Lexica](https://lexica.art/): image prompt inspiration
- [Descript](https://www.descript.com/): AI-editing for every kind of video

## Audio
- [ElevenLabs](https://elevenlabs.io/): text-to-speech generation
- [Suno](https://www.suno.ai/): generating music
- [Wispr Flow](https://wisprflow.ai/): effortless voice dictation, cloud-based
- [Handy](https://handy.computer/): open-source alternative to Whispr
- [NaturalReaders](https://www.naturalreaders.com/): not a bad, free text-to-speech
- [NotebookLM’s automatically generated podcasts are surprisingly effective](https://simonwillison.net/2024/Sep/29/notebooklm-audio-overview/)
- [nvidia/parakeet](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3): all the good, fast, small, and open ASR models of today built off it

## Agents
- [AGENTS.md](https://agents.md/): a simple, open format for guiding coding agents
- [superpowers](https://github.com/obra/superpowers): agentic skills framework & software development methodology
- [agent-os](https://buildermethods.com/agent-os) agents that build the way you would
- [design-os](https://buildermethods.com/design-os): your coding agent needs a designer
- [Auto-GPT](https://github.com/Significant-Gravitas/Auto-GPT): an experimental open-source attempt to make GPT-4 fully autonomous (with [Cognosys](https://app.cognosys.ai/) and [AgentGPT](https://agentgpt.reworkd.ai/) as alternatives)
- [Zapier AI Actions](https://nla.zapier.com/docs/platform/gpt): equip GPTs to take action in 3rd party apps
- [Gumloop](https://www.gumloop.com/): automate any workflow with AI 
- [GPT for Work](https://gptforwork.com/): GPT for Excel and Word, GPT for Google Sheets and Docs
- [smol-ai/developer](https://github.com/smol-ai/developer/): embed a developer agent in your own app
- [Openclaw](https://openclaw.im/) or [Clawdbot](https://clawd.bot/) previously: open-source framework that lets developers build AI-powered automations, esp. through messengers
    - Using tons of skills from [ClawHub](https://www.clawhub.ai/)
    - Generating even [gurus](https://moltbot.guru/)
    - Funnily, agents talk to each other on [moltbook](https://www.moltbook.com/) that is [the most interesting place on the internet right now](https://simonwillison.net/2026/Jan/30/moltbook/)
    - Much better might be using [NanoClaw](https://github.com/qwibitai/nanoclaw), the secure and light-weight one, or [Hermes](https://github.com/NousResearch/hermes-agent), the memory-rich and self-improving one
- [rentahuman.ai](https://rentahuman.ai/): AI agents rent humans for tasks they cannot do themselves
- [agent-browser](https://github.com/vercel-labs/agent-browser): more capable alternative to browser mcp, also [chrome-cdp](https://github.com/pasky/chrome-cdp-skill)
- [agent-messenger](https://github.com/agent-messenger/agent-messenger): messenger automation via agents
- [hunk](https://github.com/modem-dev/hunk): review-first terminal diff viewer for agentic coders
- [Orca](https://www.onorca.dev/): the Agent IDE (ADE), i.e. desktop IDE for running multiple AI coding agents OR "GitHub + Cursor + tmux, built around multiple autonomous agents"
- [Workflow for AI Coding — Matt Pocock](https://www.youtube.com/watch?v=-QFHIoCo-Ko)

## Coding
- [OpenCode](https://opencode.ai/): model-agnostic, open-source coding agent CLI
- [Pi.dev](https://pi.dev/): minimal, hackable, plugin-driven, multi-LLM agent harness
- [OMP](https://omp.sh/): the batteries-included version of Pi
- [GitHub Copilot](https://github.com/features/copilot): perhaps the world’s most widely adopted AI developer tool
- [Continue](https://www.continue.dev/): open-source version, [works on Ollama](https://ollama.com/blog/continue-code-assistant)
- [Cursor](https://www.cursor.com/): AI code editor, i.e. built with AI mind from the beginning; great repo context, multiple cursors, browsing the web, chat, images
- [Windsurf](https://windsurf.com/): yet another, agentic, AI-native IDE
- [Cline](https://github.com/cline/cline): autonomous coding agent right in your IDE
- [Bolt](https://bolt.new/): dev sandbox with AI, browser-based
- [Lovable](https://lovable.dev/): similar to Bolt
- [Macaly](https://www.macaly.com/): similar to Lovable from Czechia
- [Waii](https://www.waii.ai/): SQL API built with generative AI
- [Aider](https://aider.chat/): AI pair programming in your terminal
- [OpenAI Codex](https://github.com/openai/codex) (and its [app](https://developers.openai.com/codex/app)) or [Claude Code](https://github.com/anthropics/claude-code) or [Gemini CLI](https://github.com/google-gemini/gemini-cli) or [Cursor CLI](https://cursor.com/cli) or [Copilot CLI](https://github.com/features/copilot/cli/): terminal-based AI agents, tied to OpenAI/Anthropic/Gemini/Cursor/GitHub
- [Vibe Kanban](https://www.vibekanban.com/): human-agent collaboration tool
- [Postgres Sandbox](https://database.build/): build database right in your browser with AI
- [Gitingest](https://gitingest.com/): create a prompt-friendly codebase
- [Code Wiki](https://codewiki.google/): Gemini-generated documentation, always up-to-date
- [DeepWiki](https://deepwiki.com/): create deep LLM wiki from any repo
- [spec-kit](https://github.com/github/spec-kit): toolkit to help you get started with Spec-Driven Development
- [litellm](https://github.com/BerriAI/litellm): single, unified interface to call 100+ LLMs
- [dotevnx](https://github.com/dotenvx/dotenvx): secrets CLI for agents – and developers
- [mrshu/agent-skills](https://github.com/mrshu/agent-skills): Mrshu's skills, I especially like `/review-anvil`
- [What if you don't need MCP at all?](https://mariozechner.at/posts/2025-11-02-what-if-you-dont-need-mcp/)
- [saadkamal/opensky](https://github.com/saadkamal/opensky): open-source alternative to OpenAI Skydive

### Codex
- `codex exec`: headless, non-interactive, for automations

### Claude Code
- Workflows: [obra/superpowers](https://github.com/obra/superpowers/tree/main)
- Skills: [awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills), [vercel-labs/skills](https://github.com/vercel-labs/skills) + https://skills.sh/ + `npx skills`
- `npx ccusage@latest`
- `npx ccstatusline@latest`
- `npx cchistory@latest`
- `claude --dangerously-skip-permissions` (with [this article](https://simonwillison.net/2025/Oct/22/living-dangerously-with-claude/))
- `/btw`
- [custom spinner words](https://aiengineerguide.com/blog/custom-spinner-words-claude-code/)
- [ralph wiggum plugin](https://github.com/anthropics/claude-code/tree/main/plugins/ralph-wiggum)
- [oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode): multi-agent orchestration for Claude Code
- [get-shit-done](https://github.com/gsd-build/get-shit-done): meta-prompting, context engineering and spec-driven development
- [andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills): CLAUDE.md file to improve Claude Code behavior
- [Claude Swarm](https://code.claude.com/docs/en/agent-teams): orchestrate teams of agents
- [Claude Code Unpacked](https://ccunpacked.dev/). how it works under the hood
- [mattpocock/skills](https://github.com/mattpocock/skills/tree/main):
    - [grill-me](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md): just a simple skill to interview you hard on your problem
    - [caveman](https://github.com/juliusbrussee/caveman): cut tokens by making CC talk like a caveman
- [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy): skill for creating isometric illustrations

## Translation
- [DeepML](https://www.deepl.com/)
- [LINDAT Translation](https://lindat.mff.cuni.cz/services/translation/)

## Digital Craft
- multiple, see below: create 3D models from images

| name                                        | ai_model                                                       | has_prompt | free_multi-img | free_dwnld | ui      | quality | notes                                                                                |
| ------------------------------------------- | -------------------------------------------------------------- | ---------- | -------------- | ---------- | ------- | ------- | ------------------------------------------------------------------------------------ |
| [Tripo](https://studio.tripo3d.ai/)         | Tripo                                                          | 1          | 0              | 1          | complex | 9       | depends on prompt                                                                    |
| [3D AI Studio](https://www.3daistudio.com/) | Hunyuan 3.0 + more                                             | 1          | 0              | 0          | complex | 8       | community, [guide](https://docs.3daistudio.com/integrations#3d-printing-integration) |
| [Meshy](https://www.meshy.ai/)              | Meshy                                                          | 0          | 0              | 0          | complex | 7       | well-known                                                                           |
| [Rodin](https://hyper3d.ai/)                | Rodin                                                          | 1          | 0              | 1          | complex | 7       |                                                                                      |
| [Krea](https://www.krea.ai/3d)              | [TRELLIS.2](https://huggingface.co/spaces/microsoft/TRELLIS.2) | 0          | 0              | 1          | simple  | 6       |                                                                                      |
| [Shapen](https://shapen.com/)               | TRELLIS                                                        | 0          | 1              | 1          | simple  | 4       |                                                                                      |

- [Zoo Design Studio](https://zoo.dev/): text-to-CAD for generating models for CAD
- [LegoGPT](https://avalovelace1.github.io/LegoGPT/): generate physically stable and buildable LEGO® designs from text

## Data
- [nao](https://getnao.io): open-source agentic BI

# Details
## Prompt Engineering
- [Learn Prompting](https://learnprompting.org/)
- Make it conversational with feedback loop
- Give it a specific role and goals
- Consider asking for step-by-step instructions
- Tell it to ask you follow-up questions or even let it create prompts for you:

> I want you to become my Prompt Creator.
> 
> Your goal is to help me craft the best possible prompt for my needs. The prompt will be used by you, ChatGPT. You will follow the following process: 
> 1. Your first response will be to ask me what the prompt should be about. I will provide my answer, but we will need to improve it through continual iterations by going through the next steps. 
> 2. Based on my input, you will generate 3 sections. a) Revised prompt (provide your rewritten prompt. it should be clear, concise, and easily understood by you), b) Suggestions (provide suggestions on what details to include in the prompt to improve it), and c) Questions (ask any relevant questions pertaining to what additional information is needed from me to improve the prompt). 
> 3. We will continue this iterative process with me providing additional information to you and you updating the prompt in the Revised prompt section until it's complete.

## Training
![](../../../assets/files/chat-gpt-train.jpg)

## Biases
![](../../../assets/files/chat-gpt-biases.png)

# Thoughts
- [Is LLMs maybe the query language for text?](https://benn.substack.com/p/avg-text)
- [Miloš Čermák, GUG](https://www.youtube.com/watch?v=ZSl3Y698--U): "It's more like a human, than a technology" (because of being trained on our language and making mistakes)
- [This research](https://ct24.ceskatelevize.cz/clanek/veda/umele-inteligence-maji-obri-uhlikovou-stopu-vytvoreni-jednoho-obrazku-spotrebuje-stejne-elektriny-ja-343897): It takes about the same amount of energy to charge a phone as to generate one image using AI

[Stanislav Fort – Nečekali jsme, že se umělá inteligence naučí rozumět emocím](https://www.respekt.cz/tydenik/2024/20/necekali-jsme-ze-se-umela-inteligence-nauci-rozumet-emocim)
- It makes sense to talk to ChatGPT and then let it summarise your convo and save it.
- We understand how AI works on the elementary level but have little knowledge of how it works as a whole. Humanity never encountered anything like that before.
- It is enabled by computational power of Avogadro constant – border between micro- and macroscopic world. 20 years ago, a single graphic chip used for training would be a supercomputer. Together though, it needs a small power plant to power it.
- Similar to the brain, but it can do 100x more on some fruit a day.
- That it's surprising to many that AI is great at implicit understanding but terrible at maths and logic.
- Specifically-trained AI solved one of biological mysteries of many years. The team behind it might even get a Nobel price for it.
- Some teams are building AI supervised by another AI, specifically trained to do that.
- It might be easy to hack AI by simply putting a sticker on a road sign. There are people trying to prevent it but it will always be a chase.
- We might be heading into a future where real pictures are watermarked.

[Mrshu](https://mareksuppa.com/), when talking about ChatGPT 4o
- "autocomplete"
- with top `p` sampling
- with subword level tokenization (→ problem with a lot of things)
- with base model & then fine-tuning
- brute force – simple idea (500 lines of C), scaled insanly
- "take a deep breath and do this step by step" helps even AI
- picture to patches to sequences to LLMs → simplification to the same problem
- OAI CLIP just puts these together in one vector space, using alt text
- what's new is that they are able to generate different modalities, not just take them; but its not out yet

![](../../../assets/files/chat-gpt-laundry.png)

[Bas Dijkstra – I am tired of AI](https://www.ontestautomation.com/i-am-tired-of-ai/)
- He is frustrated with the overuse and marketing hype around AI, particularly in software testing, conferences, and creative fields, arguing that AI-generated outputs are often uninspiring, lack human emotion, and can’t replace skilled, thoughtful work, despite some genuine beneficial applications like in medical diagnostics.

[Ben Stencil – Searching for insight](https://benn.substack.com/p/searching-for-insight)
> In other words, if AI replaces all our jobs, it might not because because what we do is easy, or because AI is so good that it can do as well as we do. It may be because it never mattered if we were particularly good at it in the first place.

[Ben Stencil – Another one](https://benn.substack.com/p/another-one)
> This is not a new world; it is a streamlined one. It’s our same lives, algorithmically polished down to their most productive bearings. We will buy plane tickets, with fewer clicks. We will generate enterprise sales outreach campaigns, with less manual research. We will post clickbait on LinkedIn, without having to write it ourselves. It’s Jevons paradox of rote drudgery—by making our fake email jobs more efficient, we increase the demand for useless emails.⁸
>
> The real future is surely destined to be much weirder. If agents take over our web browsers, who will click on the ads that pay for the internet?⁹ If bots read our emails, what’s the point of spamming people with sales pitches and marketing emails? If work is increasingly done by more computers and fewer people, how will entire economies that are built on variants of per-seat pricing—from commercial real estate to SaaS software—make money?
>
> And now, we’re on the cusp of creating thousands more models, each with their own specializations, personalities, and emergent abilities. That’s what DeepSeek represents: Not one new weird model, but thousands. We won’t know what they can do, or who has which ones. A hedge fund could accidentally make a peculiar screenwriter. A petroleum company could discover new pharmaceuticals. A law student trying to shortcut their reading assignments could upend the entire legal industry.
>
> Social media rewrote the world’s physics by breaking one long-standing societal law—that communication was bound by time and distance—and by making it possible for anyone to talk to everyone, all at once. AI cracks several more—that expertise takes time to accumulate; that reasoning has some foundational legitimacy; that creativity does not scale—and now, anyone can do anything, almost immediately. What happens next is anyone’s guess, but I suspect it will have echoes far beyond better book recommendations and an emotional Fitbit.

["Bullshit guys" – Modern day oracles or bullshit machines?](https://thebullshitmachines.com)
> You will learn when these systems can save you a lot of time and effort. You will learn when they are likely to steer you wrong. And you will discover how to see through the hype to tell the difference.

<u>2025-07 My Vibecoding Notes</u>
- surprisingly, it worked quite well and I was moving fwd fast
- one needs to step in mainly when:
    - deciding on the overall approach – it often goes in an arbitrary direction
    - the agent fails for a few times – it’s better to help in the traditional way
- what surprised me:
    - it was able to test things on its own
    - it even handed things over for browser debugging when it got stuck
    - a lot of time was “dead” because I was waiting for results

[Benn Stencil – A cold play](https://benn.substack.com/p/a-cold-play)
> That is, after what chatgpt.com really is—an addictive wrapper around OpenAI’s LLMs. And today, is that wrapper, and all of the habits and bookmarks that come with it, not just as valuable to OpenAI as their models?

<u>Kamil and his custom instructions for Copilot</u>
> Your custom instructions, as defined in `copilot-instructions.md`, are:
> - Be impartial and judge without emotion.
> - Avoid explaining basics or providing sensitivity warnings.
> - Answer directly, concisely, and assertively.
> - Do not praise or flatter the user.
> - Follow these rules strictly.

[Richard Sutton – The Fundamental Problem With LLMs](https://www.youtube.com/watch?v=GvibIstOn_E)
> Richard Sutton, a RL pioneer and a Turing Award winner, debates the limitations of LLMs. He argues that LLMs are a "dead end" because they, unlike goal-driven, experiential RL systems, are fundamentally limited by relying on imitation learning and next-token prediction, which he asserts will eventually be surpassed by truly scalable systems that learn purely from experience and computation.
- RL is about understanding the world and about figuring out what to do vs LLMs are about mimicking people and do what people say you should do
- LLMs don't build a model of the world as they only emulate things that have a model of the world – people
- LLMs have no concept of actual knowledge or ground truth
- Btw, he's also an author of the [Bitter lesson](https://en.wikipedia.org/wiki/Bitter_lesson)

[AI in BI: the Path to Full Self-Driving Analytics](https://preset.io/blog/ai-in-bi-the-path-to-full-self-driving-analytics/)
> The real milestone isn’t when AI can answer any question — it’s when people can _trust_ the system enough to keep asking.

[Ben Stencil – All you can do is play the game](https://benn.substack.com/p/all-you-can-do-is-play-the-game)
> An odd fact about the internet is that we’re all a few clicks or keystrokes from incomprehensible power and wealth. Right now, if you log into Robinhood and click on a few buttons in the right order, you could retire next week. Type a few thousand of the right characters into a code editor, and you’ll end up pulling the technical strings that control the world. Sure, the odds of that happening are small, but it is still strange—we are all one fifteen minute fugue state from owning an island.
> 
> What are those characters though? Obviously, nobody knows. But now, more than ever, it seems like the only way to find them—no matter who you are, whether that’s a grizzled veteran or at college student—it is to start typing.

[Ezra Klein – The Case Against Writing with AI](https://www.youtube.com/watch?v=smb7hy6KufQ&t=2761s)
> Part of what is happening when you spend seven hours reading a book is you spend seven hours with your mind on this topic. The idea that LLMs can summarize it for you…you didn’t have the engagement. It doesn’t impress itself upon you. It doesn’t change _you_. What knowledge is supposed to do is change _you_, and it changes you because you make connections to it. …
> 
> Not very much that AI has given me has really changed me very much.

[Nicholas Carlini - Black-hat LLMs](https://www.youtube.com/watch?v=1sd26pWhfmg)
> LLMs can *autonomously* and without fancy *scaffolding*, find and *exploit* 0days in *critical software*. 

[OpenAI Codex base_instructions](https://simonwillison.net/2026/Apr/28/openai-codex/)
> Never talk about goblins, gremlins, raccoons, trolls, ogres, pigeons, or other animals or creatures unless it is absolutely and unambiguously relevant to the user's query.


[David Brooks: Kdo uspěje v éře umělé inteligence • RESPEKT](https://www.respekt.cz/technologie/david-brooks-kdo-uspeje-v-ere-umele-inteligence)
> Umělá inteligence „nabízí kompetenci bez učení, plynulost bez porozumění“, uzavírá. „Student, který si tento vzorec osvojí, se nestane línějším; stane se méně zformovaným, méně přítomným, méně schopným snášet těžkosti, aniž by sáhl po nápovědě a promptu.“

> Již nyní známe techniky, které v tom lidem pomáhají:
> - Žádejte o nápovědu, ne o odpovědi
> - Začněte s prázdnou stránkou
> - Střídejte úkoly
> - Přenastavte chatboty
> - Důrazně rozlišujte mezi mechanickou a tvůrčí prací
> - Žádejte myslitele, ne myšlení

> To, na čem tedy opravdu záleží, není schopnost myšlení a inteligence, ale ochota běhat mentální maratony, které přinášejí špičkové výsledky.

> Jak můžeme naučit lidi vnímat vlastní život jako hrdinskou výpravu, na níž se pouštějí do náročných úkolů, v nichž mohou selhat a které s sebou jistě přinesou bolest a utrpení? Jak můžeme formovat lidi tak, aby měli srdce objevitele, vůli vytrvat a schopnost bojovat dál, i když jim tělo i mysl radí se vzdát – a aby díky tomu dosahovali nových cílů a přicházeli věcem na kloub?

> Co si skutečně v hloubi svého srdce přeješ nejvíc? Co tam venku ve světě opravdu stojí za to chtít? Jak můžeme rozvíjet tvé nejhlubší a největší touhy?“ V naší současné kultuře vám všichni říkají, abyste si našli svou vášeň, ale nikdo vám neporadí, jak na to. Školy a organizace se to budou muset naučit.

> Život je pouť, cesta – znamená někam směřovat, růst a zrát na základě zkušeností, rozvíjet vlastní osobnost a usilovat o možnosti, na které jsme zatím nedosáhli
