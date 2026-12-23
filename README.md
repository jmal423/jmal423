![João Lopes — Software testing and development](./assets/profile.svg)

I grew up in Portugal, moved to the Paris area in 2016 and studied C at 42 Paris. Most of my projects start with something I want to use. On a team, I’m usually the one organising tests and figuring out where someone might get stuck.

[LinkedIn](https://www.linkedin.com/in/jl423/) · Portuguese, French and English · Conversational Spanish

## Selected work

### Blindtest · From a game for friends to 1,400 players

I couldn’t find a music quiz I liked, so I built one. I started by assigning genres to songs by hand, then tried local AI models. That gave me a new problem: how do I spot the wrong suggestions without turning the whole evening into data entry?

I made a mini-game in the admin panel where I could review the suggestions and correct them as I went.

Once the game was on Discord Activities, around 1,400 people played it in under four months, with no SEO.

| A round | Reviewing a suggestion |
|---|---|
| ![A round in progress, with sample players](./assets/blindtest-round.png) | ![The review mini-game](./assets/blindtest-review.png) |

[Code and screenshots](https://github.com/jmal423/blindtest-music-quiz)

### Ghost · Screenpipe Hackathon

My team built a desktop app that turns recurring tasks into workflows people can inspect and replay. I focused on usability and visual consistency. I also automated a walkthrough that follows a user from a stock report through a budget change to the final report in Slack.

![A recorded task shown as a workflow in Ghost](./assets/ghost-workflow.png)

[See my contribution](https://github.com/Mohammed-Maghri/hackathon_screenpipe/pull/5)

### Minishell · Reproducing a crash

While building a Unix shell with a teammate at 42, I found that redirecting input from a missing file could crash our shell. I documented three inputs that triggered it and what the shell should have done. I also built a separate pytest suite covering seven shell commands.

![Seven builtin tests passing](./assets/minishell-tests.png)

[Read the bug report](https://github.com/erengazioglu/42-minishell/issues/8) · [Explore the test suite](https://github.com/jmal423/minishell_42-builtins-tester)

### Valgrind42 · Tracking memory in C

An AVX-512 compatibility issue got in the way of checking my C exercises. I built a small Linux tool that tracks allocations while the program runs natively. One important limit: it can tell me what’s still allocated at exit, but it can’t tell me whether the program lost the last pointer to it.

Testing it on a small program showed that it reported no leaks when memory from `strdup` was never freed. I fixed that.

![A 13-byte leak being reported](./assets/valgrind42-leak.png)

[Explore the code and usage guide](https://github.com/jmal423/valgrind42)

### Remote Display · A new video codec (in progress)

I'm adding the PyroWave codec to Remote Display, so a Windows PC can receive a Mac's screen. The diagram shows what works and what doesn't yet.

![Status of the PyroWave integration](./assets/remote-display.png)

## At my workbench

I work with C, Python, Git and Linux. I use Codex to explore unfamiliar code and prototype ideas. Away from the editor, I build PCs, repair phones and run my own servers.
