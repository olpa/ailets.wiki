## Milestones

- ~~Have a Python-based command-line tool~~
- ~~Support openai models in the command-line tool~~
- ~~Rewrite Python actors to the streaming interface~~
- ~~Write an orchestrator for streaming actors~~
- ~~Activate streaming in gpt~~
- Write a sample WebAssembly actor
- Try realtime api from openai, with WebSockets
- Rewrite the actors in rust/WebAssembly
- Rewrite the orchestrator in rust/WebAssembly

For the first version:

- Support of openai gpt, claude and local llama
- Native command-line (Linux, Mac, Windows)
- Python native and WebAssembly


## Next steps

I'm on the task "Write an orchestrator for streaming actors" as of 29 November 2024.

PLEASE HELP ME HERE: The step "Rewrite the actors in rust/WebAssembly" is independent, you can work on it without interference.

Some links:

- [gpt4o actors](https://github.com/olpa/ailets/tree/master/pylib-v1/ailets/models/gpt4o)
- [standard library actors](https://github.com/olpa/ailets/tree/master/pylib-v1/ailets/stdlib)
- [documentation](https://github.com/olpa/ailets/tree/master/docs)


## High uncertainty

It's not possible to specify the interfaces between components in advance. In fact, the whole project is mostly a research to develop the right architecture.

Before doing things "for eternity", create several throw-away versions to find unexpected surprises and build experience.

Don't wait for others. Gamble for interfaces and use what you already have.

I personally prefer the top-bottom approach:

- Pretend that all the components already exist, and create a top-level tool that integrates the components
- In the first version, use mocks for the components, to somehow pass tests
- Then replace the mocks with real functionality


## Workflow

Break your task into smaller tasks, create tickets. A ticket corresponds to a small merge request.

The code should be covered by tests and be linted.

Let's merge everything into "master" first.

Please subscribe to the project notifications and review MRs of others.

For discussions, do them in tickets and MRs.
