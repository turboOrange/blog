---
title: working with ai
date: 2026-12-24
authors: cgauthier
tags: [ai, personal experience]
description: What I learned by using AI to get things done
---

# My overall experience

As a software/firmware developer AI have been involved in my work since late 2024.
I was still mostly developing by hand. I didn't really have time to learn how to use it. I was managing being full time at my job,
full time finishing my BAC in computer science and having personal difficulties. At the time, I didn't understand the appeal. I used it for autocompletion and I still don't know why people would use it for that. The og autocompletion is fast, accurate, knows the context that matters. AI autocompletion is more often than not useless junk appearing in front of your cursor making it hard to read the code correctly.

I stopped using it like that within days. Then there was the inline edit version. I tried to use it that way but it always gave me code I needed to reshape after. Not really usable. I was supposed to have a premium account with GitHub Copilot at the time but I believe it wasn't cause I only had the base models. I didn't notice at the time. Like I said. I had no time to give for learning it. AI was barely usable at the time and I was bad using it.

In 2025 I was working in another company after a long work searching time. We had access to Copilot again. During my job search time I had GitHub Copilot and worked on personal projects. I really wanted to find a flow that would make me go faster and still have the code quality I had without using it. At the time I was using a lot of in IDE agents. It gives a cool interactive experience. One thing I noticed is that it limits you to 1 agent running by IDE opened. That's kind of limiting when the idea is to go fast. At work at the time, I wasn't working on complex things so it was fine tho.

2026 is where I started to really get the groove with AI coding. I realised that there is no reason to use AI embedded in IDE. That it's ok if I don't like the implementations with my favorite IDE, neovim. In-terminal harness is the most usable version. So, Claude Code, OpenCode, Vibe Code. I do have a preference for opencode for the freedom it gives but every version of it is good. I use neovim always opened in an other terminal to look at the changes and edit. I use git worktree to be able to work on different PRs at the same time and I use multiple desktop to represent my different parallelized work. Now that I do firmware, embedded OS and backend work, a setup like that is really powerful.

That's enough geeking about tools like I do 80% of the time in my head. How do we use all of this to code?

## code style

We have all our code styles. I acknowledge that. But some are more prone to mistake and AI is also influenced by style since it's a human simulation. I'll give you my language agnostic style:

___

### Documentation
Give every file/module, type, and named function/method a concise documentation block using the language's native documentation convention: doc comments, docstrings, XML documentation, or equivalent.
File documentation explains the module's responsibility and important invariants. Type documentation explains its meaning and valid states. Function documentation explains its purpose and contract, including non-obvious parameters, return values, errors, and side effects.
Keep documentation valid for the language's documentation generator, including links and references. Update documentation with the code.
Use inline comments only for essential why: a non-obvious invariant, safety constraint, performance requirement, or workaround. Prefer clear names and structure over comments narrating what the code does.
Never leave stale documentation or commented-out code behind.
### Decomposition and naming
Split procedures into small private or module-local functions named after the step they perform, even when a helper is used only once.
Give each function one clear responsibility. Keep the public API minimal.
Use intention-revealing names that make the code understandable without additional narration. Avoid generic names and unnecessary abbreviations.
Never exceed two levels of conditional or loop nesting. If a third level would appear, extract a private function, use guard clauses or early returns, or express the branching with pattern matching or a collection pipeline.
Functional style
Prefer immutable values and declarative operations such as map, filter, fold, and reduce over manual mutation when they express the intent clearly.
Prefer transforming collections over manually constructing them with loops.
Use a plain loop when it is genuinely clearer or avoids problematic allocations or complexity. Correctness and readability take priority over avoiding loops dogmatically.
### Branching
When branching on an enum, variant, status, or other finite value, prefer an exhaustive switch, match, or pattern match over an if/else if chain.
Where the language supports it, make adding a new variant produce a compile-time error until every branch has been updated.
Avoid wildcard branches that silently hide unhandled internal states.
At external boundaries, explicitly parse, reject, or map unknown values. Never silently convert invalid input into a default state.
Finite states and data boundaries
Represent every closed set of values—such as status, kind, type, state, role, channel, or processor—as an enum, sealed type, discriminated union, algebraic data type, or equivalent. Do not use free-form strings or integers.
Do not encode one finite state as a collection of independent booleans.
Parse and validate external data at the boundary, then pass the typed value through the internal code. Preserve the established wire format.
Use the type system to make invalid states unrepresentable where practical.


___

You can read it. It's not that long. With that style, it's just harder to make mistakes. The intention is more explicit, there is not too much useless comments. It's just an overall pleasant code to read that usually comes out of it. Side note: Don't let AI company gaslight you into thinking you don't know how to develop. I did the Claude Code 101 course by Anthropic and they say something like "Do you know what using good practice mean? Then don't expect claude to know." and then they tell you you have to be explicit. In reality we know what it is. It has been documented. We got advices from our teachers. We collectively know what it is. It's really just Claude or Mistral or GPT that seem to have no idea out of the box.

## doc

One thing that seem to work well is to create a folder, you call it doc and you put some files with open knowledge format in it. If you're starting a new project, you can pour all your intentions, architectural decisions, tools you want to use etc. You or your agent can then create an explicit most exhaustive possible plan.md file with stages. 

## starting up a new project
That's what I excel. I'm an expert in starting thing and never continuing them;). So I started a lot of project and this is what worked best for me using agents:

You create all your most detailed doc and plan. Don't feel bad if it takes a long time. The best it is the easiest the rest of the process will be. You ask  an agent then to do phase 0 that's the scafolding generally. The best is to tell it to ask you for every architecture and UX decisions with the 1 3 1 method. In my experience it never worked but it's a good thing to try. Then, when it's done, you read every lines. It can be 5000 lines each stages but take your time. You just programed 5000 lines so it's ok if it takes an extra 30 minutes quicksilver. Make sure you understand the purpose of every function. 
- Check if the interfaces are what they are supposed to be. 
- Make sure there is no unwanted extra feature. 
- Verify that it actually applied the style.
- Verify that the phase is actually done.

Then merge.

Then you start a new session and ask it to review phase 0 and make sure it's really done. It will almost always find something you didn't spot. Ask it to fix it. Then ask the same session to do phase 1 since it knows where we are at that moment. I heard that people like to use two different ones for evaluating phase 0 and doing phase 1 but I don't see any problem with it. Just don't tell it it will do the phase 1 right away. Let it be adversary for a moment. You review the code then do it for 1 and 2 and review the code and so on until it's done. Interestingly, I was able to do that only with the GitHub and Mistral's vibe app on my phone. I found a bunch of problems by reviewing the code myself that the AI didn't and the AI found a bunch of things I didn't. The fact that you read every line changed keeps cognitive debt low. Side note: Just the fact that we are talking about cognitive debt on a project you are the only dev on is just insane to me.

## making your project's parts fast kiss each other

An other thing I found AI useful to work with is when coding at interfaces. I will say something that might shock some people but I do believe it's a better use of AI if the same developer own both sides of an interface. What I mean by that. Normally you have your backend dev and front end dev. They exchange API structure then work each on their part and then it works together, they kiss. Now, with agents, one developer can ask an agent to design the API format. approve it then this agent can spawn 2 new agents that will work on both sides of the API. I'm talking about web technologies here but this is also valid for your MQTT interface, your database maybe. Anywhere where two parts use a structure to communicate, you want to verify and approve the shape of the interface then make agents work in parallel on it to save time. So make your firmware developer a bit backend developer. Make your front end developer a bit full stack developer. 

## useful concepts
There is some useful concept found in AI courses and from people around me.

### 1 3 1 
That's a technique my boss used on me and I used it on my agents and I found it really smart. Ask your agent to ask you questions in the 1 3 1 format. That means 1 problem, 3 solution, 1 recommendation. That way, you have context, choices and an highlight one. I came to the conclusion that no matter the model, agents just have poor choices so the recommendation is not what I recommend to pick by default. It's like 1/3 chance to be an objectively bad decision. Ask for more context if needed.

### The 3 habits
I think everything boils down to that:
- Delegation
- Discernment
- Diligence

I think it's 3 words to keep in our minds while using AI to do anything.
That came from an Anthropic course to me.

### prompt structure 
There is more than one good convention. I will share the ones I know.
They are really similar so you can just get a general idea by looking at them: 

#### Claude 101 style 

- Goal / Context: Set the stage and background.
- Task: Define the exact action.
- Rules: Specify tone, format, and constraints.

#### 4-Part style

- Goal: What you want.
- Context: Why you need it and who it is for.
- Source: Information or data to use.
- Expectations: How to format and deliver the output.

#### role based style

- Role / Goal: Who the AI should act as and what needs to be done.
- Task: The specific action to perform.
- Context: Background details, examples, and constraints.
- Format: How the final output should be structured.

When I talk to someone I generally start by the context so when I give the goal they understand where it comes from.
An LLM gives more importance to what starts the prompt so you're better starting with the goal then going by order of what's important.
Understanding this helped me. I do get better results that way I think. I even started to name the parts like: 
goal: blablabla
context: blablabla 
source: blablabla 
expectations: blablabla 

That's just for me to read my own writing better. 

### How to see your AI from my experience
It's hard to not do some anthropomorphism when working with an AI. You know it's not a person but you want to see it just like it is for a moment. But what way would we look at it.

It's really confident and knows a lot so I think naturally we tend to see it as a really knowledgeable person. Like a really useful colleague.
It also has really bad judgment. If you don't tell it not to it will write code like your product is a tutorial. It badly choose the architecture and often will not ask you for your input. They keep trying to make more capable LLMs but in practice when you're in the Mistral Large 4 to Mitos and everything in between, what really changes is just how much information it can take before going crazy. They start to feel at that point interchangeable for most tasks.

In a course I did with IVADO, they asked us a task. I think it was planing an activity for the Christmas party and there was some constraints. All the participants ended up with really similar answers. Some where on claude, some on ChatGPT and just to be the hipster in the group I was using Lumo, the Proton's attempt to make an LLM, privacy first. I was surprised of how close even what I got was close to the others. The wording of the results where different but all when online with similar words and got the same activities.

I tried to make it give creative answers and everything I got was ideas that already existed in the wild.

An other thing I noticed is that it will fail sometimes to follow a rule in your AGENTS.md. But weirdly consistently however you rephrase it. For example, even if I tell it to ask me questions in some situations it will just decide for me. 

So those are the limitations of LLMs that I see.

- It has no creativity, only the appearance of it
- It has no capacity of judgment, only the appearance of it. It will even fail at it in ways you can't imagine
- It will not always fully follow what you ask but in a consistent way.

Why it's useful
- It can easily make something that sort of work
- It kinda knows everything like it just read about it
- It's speed is only limited to compute

So, if you want to anthropomorph it, we could imagine it being someone that just did every single tutorial in the universe and checked every repos on github but somehow never experienced the effects of a bad judgment and never even thought of building anything.
It's like a person with the knowledge of a senior but no experience, not even school.

I think that's it. It has the knowledge but not the experience. 

### How to interact with it 
Don't trust it and I mean it.
Be extremely adversarial to it.
Verify everything.
Assume it tries to hide something
Be paranoid with it.

## How I feel about the state of AI

As someone that likes to see projects go forward, I find it really cool. As someone that likes to smash my head on a problem until I figure things out, it's kinda lame. I miss the days where I finish the day barely able to say a phrase cause I used all my braincells for the day.

I wish there was no generated music, image, books. That's the summum of I don't care about the product, I just want the money.
I hate that small shops use it to make graphics.
I hate that it gave us an era of bad software and employment issues.
I hate that my job is now somehow contributing to global warming in a big way. I thought I dodged that one.
I hate that it made buying any compute now not affordable for a lot of people because of it.
I hate that they are destroying books for somehow being legal to train on them.
I hate that consent asking is skipped cause they just need it to make it happen

I do think it's a really cool tech without all the social context.
I wish I could run my own open-weight models at home for coding.

Basically I love the tech and kinda hate everything else around it and it might be a surprise for some that see me actively trying to improve myself using it. 

I'm hopeful for the future tho. Mistral is a company that I support at the moment. I think they are showing what an AI CEO should sound like and what a well taught AI company should look like.

I do believe we will have access relatively soon to local models that are in the Mistral Large 4 kind of more than enough for coding kind of power.
I believe in the experts kind of models where they are not 100% active all the time.

I do believe that even if a project needs less dev, more projects will exist and eventually the employment gap will return to normal. Companies will just be expected to grow their products faster.

I do believe AI models will get greener

I do believe people will figure out that AI slopping publicities and their commerces just look cheap and should be avoided.

I do believe that devs will finally realize that if they don't look at the code it will just become an unusable mess.

Mathieu Lachaine, my CEO at Sentiom told me something that reflects all of this. AI is just an accelerator. It amplifies what was already bad and what was already good. We just have to push the needle in the right direction.

