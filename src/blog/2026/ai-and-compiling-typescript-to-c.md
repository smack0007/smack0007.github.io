---
Title: AI and compiling TypeScript to C
Subtitle:
Date: 2026-11-29
Tags: ai, copilot
---

I'm being forced to change my employer and so I have a bit of downtime as
the details are worked out. My next job is going to require the use of more
AI than I currently use and so over the last couple of weeks I've been really
trying to build something with AI. I'm taking on a project that I've attempted
multiple times in different forms which is attempting to compile one language
into another.

With the recent release of [TypeScript 7.1 Beta](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-beta/)
it is now possible to use the go TypeScript Compiler API from within node.js. I wanted
to play with these bits and though I was quite skeptical at first, the [MAI Code 2](https://microsoft.ai/news/introducing-mai-code-2-and-mai-code-2-flash/)
model has shown itself to be quite capable of helping me build this project.

<!--more-->

I built the inital repo structure and the absolute minimum version of the project that
could only compile functions and the simplest statements. At first I only asked the model
to help me with infrastructure tasks as I did not think the model would understand how to
use the new TypeScript Compiler API. Eventually I gave in though and was presently surprised
how well (and how quickly) the model could get new features implemented.

I carefully reviewed every line the model produced at first. To start with the changes were
small enough that this was managable. I would have the model refactor things as I saw fit.
Eventually I sat up a concept of E2E tests which are just programs that get compiled to C
and can then are run and compared to their expected output. The model has picked up on this
(it's in the agents.md) and it uses these test to verify all new changes.

An almost scary moment was the first time the model decided to create it's own e2e test without
me instructing it named the test almost exactly how I would have named it.

I tend to talk to the AI as if it were my intern and one time after asking it was is blocking
us from getting feature X implemented it responded:

```
Today, the blocker is heterogeneous variadic runtime dispatch.
```

Which is just nuts to me. I realize the domain language of the project is a domain langauge that
would be present in a lot of training data, it still put a smirk on my face though.

Not everything is great about working with the AI though. The file that is responsible for the
emit process has grown well beyond my capability to review and understand everything that happens
inside of it. I realize that there is no way this file will ever be small even if I start splitting
it into multiple files as there is just too much logic related to emitting the C code. I've tried
multiple refactoring sessions with the model and after a few more features have been implemented it
feels like I need to do it again.

I've accepted this though as it has allowed me concentrate on other things like what does a custom
runtime for the project look like and how does interop between the C world and the TypeScript world
work. I would never have gotten this far as a single developer if I wasn't using AI.

At this point I've basically got a working compiler with most of the TypeScript/JavaScript features
implemented. I've decided not yet to open source the project until I've built (mostly by hand) a
significant set of smaller projects with the compiler.
