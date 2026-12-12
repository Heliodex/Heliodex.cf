---
{
	"title": "Heliodex project update – November 2026",
	"summary": "Monthly post for November 2026 about Heliodex's projects",
	"created": "2026-12-11 23:24 UTC-5",
	"updated": "2026-12-11 23:24 UTC-5",
	"tags": ["monthlyupdate"]
}
---

There's always so much to write about. These update just seem to grow if I don't keep them in check, so I'm cutting this one as "late enough" and publishing it... now. Welcome to the update for everything I've been working on throughout November!

## [Mercury](https://github.com/tp-link-extender/MercuryCore)

Mercury 3 now has [162 users](https://mercs.dev/statistics) on site.

The stripe-gradient library previously used for the landing page background has been vendored and typed with TypeScript, kind of like the days when it was vendored, except back then we just ignored the type errors rather than dealing with them.

The codebase underwent a few migrations: to the new SurrealDB 4.0, to SvelteKit 3, and to move all Site forms to use Remote Functions (finally merging the [forms](https://github.com/tp-link-extender/MercuryCore/tree/forms) branch that waited for so long).

Large portions of code have been refactored & extracted, and database queries have been centralised. This is so that finally, after so many years, proper unit tests could be added to them. Docs have been updated to comply with clearer prose guidelines, which has helped with the new pages we've been working on. PRs were merged to [fix tabs in textareas](https://github.com/tp-link-extender/MercuryCore/pull/489) and [make MD5 hashes configurable](https://github.com/tp-link-extender/MercuryCore/pull/488), thank you Table! Plenty of security issues were fixed too, and now navigating to [mercs.dev/%FF](https://mercs.dev/%FF) no longer crashes the entire Site process due to a logger mishandling.

The functionality of the RCCService proxy has been merged into the Orbiter, which now handles both use cases. This is useful for us as the 2 services no longer run on separate machines. The new Orbiter now also handles gameservers with RCCService! We haven't thoroughly tested this since we have no need to for the time being, as Mercury 2013 servers will still be hosted using Studio. Anyway, at least the website has its RCCService back now.

## [Half Life](https://github.com/hackclub/halflife)

Half Life is now at the end of Week 10. The dropoff apocalypse arrived when we announced the destructuring of the build weeks at the end of Week 5, and since then DAU has only been down, with no day exceeding 30 users.

One thing that we're happy to have down is the length of the review queue, thanks to the new review platform ported from [Fabricate](https://github.com/hackclub/fabricate) and the reviewers we've been onboarding. More reviewer incentives have helped with this too, including the recently announced Half Life hoodies and posters!

The admin panel got revamped, with a much easier to navigate design (hotkeys & a sidebar) and more pages. This includes a really awesome disputes view, which will allow us to get through the dispute queue a lot easier, especially given that we ended up disabling users from opening new disputes the day after we implemented it.

Physical fulfilment is underway! Our Amazon business account has surprisingly not yet been banned, and it's very fun to watch agents speed through the Amazon interface placing order after order, at least until the "I am human" checkbox shows up.

## [better-deploy](https://github.com/Heliodex/better-deploy)

The wt deployment tool now includes improved performance, memory usage, and startup times for deploying trusted apps, by just running them natively with basic OS-provided sandboxing tools rather than virtualisation or WASM. Welp, I guess the real cross-platform assembly language was the friends we made along the way.

wt seems to use a lot of disk space for some reason. This is probably due to the default daily database backups. It would be nice to have a system for this that doesn't require so much duplication of data.

## [Ire](https://github.com/Heliodex/ire)

Ire is a new review tool, originally designed for Half Life, built to run on wt. As with most apps on wt, it has a Go backend and a static SvelteKit frontend, Jamstack-style. It's the largest app built on top of wt, and the issues I've encountered while building it may be a portrayal of the fact that server-side rendering *might* actually solve some problems &ndash; I ended up running into a fair amount of flash-of-unhydrated-content and client/server mismatches (404s upon reloading and the like). Anyway, that's something we'll deal with later.

My initial prototype was a design similar to [Ari](https://github.com/hackclub/ari), just with some of the required fields I didn't like removed. It had the same 2-pass review style and the same information-heavy review interface. It had a main queue area with a badass filtering/search system, lot of information for each row, plenty of hotkeys, as well as detailed info about project stage, theme, submission time, maker, screenshots, and a list of as many as 30 repo checks as tiny icons. It was good for getting an "overview" of the entire review queue quickly, though as I moved on I realised that it wasn't really what I was looking for since most reviewers wouldn't care or be focussed on a lot of the info being displayed. Again, it was information-*heavy*, when what I really wanted was information-*dense*.

The problem with the Ari-style 2-pass reviews are that they duplicate work between 2 classes of reviewers, by design; they require reviewers to write a lot of info in a lot of fields while at the same time dealing with all the project's info on 1 page, which tends to be slow; and they don't enforce checking every important aspect, so reviewed projects are likely to be returned for only a subset of the problems they actually have.

A revamp of Ire resulted in a much different system. I did like the ease of getting an overview of the whole review queue, though that can be done easier and more intuitively with data visualisation: just have an overview page full of charts. The main queue disappeared entirely and was split into a number of "stations". Effectively, there's an invisible Station 0 where projects with repo checks are rechecked and automatically returned if they fail, and sit and retry if they error. After that, there are 5 main stations:

- Triage: cover images, descriptions, repo links, required images, maker's profile
- Journals and time: deflation per-journal, timelapses, and Hackatime data
- README and claims: whether it describes the project, whether specific technical features are named, whether commits belong to the maker
- Hardware and firmware: whether the BOM matches the designs, whether firmware matches claimed features, plausibility of the design
- Synthesis and decision: what findings to return, whether the previous stages are complete, the built justifications, internal notes

For the 5 main stations, each consists of ~5 yes/no questions only, and the reviewer is presented with only the information necessary to complete that stage ("let's review the journals, here are the journals. let's review the hardware, here are the hardware files. let's review the README, here's the README."). This aims to minimise effort and cognitive load on the reviewer's part. The questions are so simple they're almost insulting to the cleverness of the reviewer, yet they build upon each other to generate a written justification, similarly to how Peaks makes a similar kind of thing for the deflation justification except for all of the fields at once.

No station depends on the previous, so although the default flow is for projects to advance through the stages, they can be reviewed in any order &ndash; a reviewer consigned to a specific station can always review projects at their station without blocking on any other.  
The repo checks are supposed to be things that are trivially checkable with code. For the yes/no questions, these are things that could be done with an LLM too in a more structured way than Macondo's Grok-dump and a more impactful way than Ari's basic AI check system.

The more traditional interface and experience of the ported Fabricate review platform was chosen over Ire due to its better fit for Half Life, though I'd be happy to revisit Ire for another programme in the future.

## [Peaks](https://github.com/Heliodex/peaks)

Peaks was updated to only use public Lapse APIs, so it no longer requires logging in! This makes it another step easier to share Peaks links with other people, even if it's just because it's a convenient way to share multiple lapses.

The backend, now more minimal without the need for authentication, has been moved to run on wt. It basically just handles proxying for timelapses at this point. Some upgrades were made to performance, especially scrubbing and idle time tracking, and a new histogram is now listed below the timeline displaying how much each frame has changed from the previous. Hotkeys & accessibility are now also a bit better, and the codebase was linted more heavily in an attempt to reduce bugs.

Lapse is considering introducing some brilliant new APIs for timelapse metadata (recording time, cuts, AI categorisation, possibly even cursor position!!), which I've tried to convince them to make these APIs public for every timelapse so that Peaks can use them.

## [Forkmat](https://github.com/Heliodex/forkmat)

This is a tool I've wanted to build for a long time. It's no secret that [gofmt's style is nobody's favourite](https://www.youtube.com/watch?v=PAAkCSZUG1c&t=8m43s), though as much as I admire the consistency of Go code caused by its 0-config approach, its strong adoption in the Go community, and its ease of setup, I've lost my drive to continue working with the language when it's being held back so much by its formatter. [gofumpt](https://github.com/mvdan/gofumpt) is great, though its backwards compatibility with gofmt means that it can't fix the problems that gofmt has.

Inspired by my work on Luau formatting tools as part of experiments with Coputer, I wanted something extremely strict and more tailored to my own style of writing Go code. Forkmat, which begun from a fork of gofmt itself, does the following:

- Ignores horizontal whitespace alignment entirely (FINALLY)
- Orders functions with their callers below their dependencies, as is correct and non-backwards
- Orders functions/methods, types, and constants alphabetically
- Joins struct definition fields and function parameters where 2 adjacent fields/parameters are of the same type
- Converts variable declarations to constants where they can be
- Joins variable declarations before loops or conditionals into their initialisation statement where they can be
- Joins type, variable, and constant definitions into groups
- Splits a file into sections: types, constants, variables, and functions
- Orders switch statements matching constants to match the order their constants are defined
- Forces numbers of blank lines in various places, including above return statements
- Moves 0-initialised variable declarations to named return values where they can be

...and a load of other things to make my code match my programming style. After 4 years it's finally made the language bearable to work with, even though it has for a long time been my [most used](https://hackatime.hackclub.com/@Heliodex).

I've used Forkmat to format all of my existing Go codebases, some of which I thought I'd never touch again. If I'm going to introduce inconsistency, I'd better make it *consistent* inconsistency. The tool has a number of flags which can be applied incrementally, with the `-strict` flag adhering more strictly to the AST rather than respecting your existing formatting, and the `-all` flag doing everything at once.

I'm extremely hyped for the release of [Go 1.28](https://go.dev/doc/go1.28), which will allow "omitting the type of a composite literal whenever its type can be inferred from assignment context". This will be huge for decreasing some of Go's type verbosity, and Forkmat will be updated to remove type qualifiers where possible as soon as the new Go release drops.

## [Coputer](https://github.com/Heliodex/coputer)

In turn inspired by my work on Forkmat, I returned to Coputer to give its formatter experiment a few upgrades. It no longer omits syntactically invalid code caused by attompting to unwrap parens around type casting, and automatically splits chained conditionals onto multiple lines if their 1st member is a boolean literal (`true and` or `false or`).

Integrating the CST data and relying on that somewhat has allowed us to make more interesting transformations. Union and intersection types now split onto multiple lines automatically if begin with a leading | or &. Tables use commas to split members when splitting over multiple lines, and semicolons otherwise &ndash; this (or the reverse) is something I've wanted in a Luau formatter for so long, and it's actually a really nice improvement to be able to choose exactly how table literals (and the corresponding type syntax) should wrap, especially for things like multidimensional tables in either nested or flat format. The formatting is also adjusted by whether the table has a trailing separator. If Luau's syntax supported the same for function arguments or parameters, I'd do the same for these too.

We can use the same multiline-aware formatting to strings, to prevent them from always being collapsed onto 1 line too.

There's also a`-compat` configuration option that enables automatic replacing of existing single/multiline versions to ones which are formatted the same way without the need for the flag. I guess I could make it the default, though it's just nicer to have these things be explicit in non-whitespace syntax.

## [Tracker](https://github.com/Heliodex/tracker)

If you remember this little project from June, it was an attempt to build a text-based format for tracker music, with a parser to transform the format to and from XM files. My goal for this was to see if LLMs would be able to write music by editing the text format. I wrote the original implementation myself, due to the fact that computer code is a sacred medium that can never and must never be touched by the infinite slop machines. Music, however? Nah, not really.

Obscure comedy aside, I also wanted agents to be able to build samples on their own, and realised that I could add a text-based format for this rather than having them use command line tools like [SoX](https://github.com/chirlu/sox). This allows for layering sounds of different waveforms on top of each other.

Then, I took some models and gave them the task of writing tracks in the text format, and some of them were decently good. Comparing them to some of my own experimental pieces, they generally didn't have super complex beat structures, though were perfectly able to pick out sets of notes that worked well together better than my tone-deaf ass ever could. However, I realised there was a problem: agents weren't writing the text format directly, instead making ad-hoc Python scripts to generate the text format. This is when I decided that I wanted a defined API specifically for writing the text format, so I implemented a Go API for building tracks, later bypassing the text format directly, both for main pattern & config files and for built samples.

Implementing the Go API is what pushed agents to start making songs that were decently good/enjoyable to listen to. The next problem I encountered was that as the track list grew, agents would repeatedly copy patterns and styles from existing songs. The note pattern written in the very 1st song ended up copied over about a dozen others. Once I had around 20 tracks, I went through and cut it down by rating each of them 1-5 and removing anything lower than a 4. This left me with 12 tracks and a better & paradoxically more diverse starting point for other agents to compose from.

I began to experiment more with different baselines of making music from. Some I asked to repilcate existing tracks in new styles, or try to make something like an existing track, or extending an existing track, or working back and forth with the agent while providing it sections I had composed myself, to combine both of our strengths (this is what I think produced the best songs). An interesting strategy I tried was to download a raw audio file of an existing song, either tracker (XM or converted to XM) or raw (Opus (not the model) being my format of choice), and provide it to the model. Asking models to replicate tracker music styles generally produced dire results when asking them to use the existing samples, and much better results when asking them to make their own that sounded similar. Asking models to replicate raw audio files as new tracks also produced mixed results, with both rather unremarkable and truly brilliant songs coming out of these.

For the raw audio replication, handholding the agent and working with it until I got something I liked was still the best strategy, however I was surprised by what models were able to 1-shot with no other instruction. This seemingly doesn't really depend on the general capabilities of the model, maybe due to it being a really niche/specific task, as I've seen happen previously. Both small & large models were able to produce both meh & brilliant pieces, unsurprisingly at random when not otherwise instructed. New models like Muse Ember 1.1 (👀 come on Meta, open-weights *something*) and GPT-6.3 Astra (i guess bro) have native audio input capability, so it would be really awesome to see how they perform on these tasks.

I'd love to play with this more in the future, since plenty of the songs it's produced are already in my work playlists.

---

There's not really a section I can put this in yet, though I've been throwing more random ideas around in [VM](https://github.com/heliodex/vm), in the hopes that I can actually produce something usable out of it. I recently ended up with an awesome prototype with a simple bootstrapped language, as well as a hashed/content-addressed jet system. At this point the problem I'm running into is balancing the complexity of the jets (and avoiding cheating and jetting everything) with the performance of the VM itself. I hope to figure something out so everything doesn't have to be written off in the name of actually getting it running reasonably well on all hardware.

Also, there's something pretty big and very funny that I'm working on with one of my projects. I can't tell you about it at the moment because it would destroy space-time causality. Plus, it would ruin the surprise.

I promise I'll be up to plenty of stuff in December, so can't wait to see you then in the next edition of the monthly update!
