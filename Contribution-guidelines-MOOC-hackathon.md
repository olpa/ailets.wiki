## TLDR

- Go to <https://github.com/olpa/ailets/labels/key-result>
- Self-assign yourself a ticket
- Submit first MR within 72 hours


## Technical stack

WebAssembly, Rust, Python.

At least one person is required for each role:

- **Communicator**
  - Turn individuals into a team
  - Present the team and the results externally
  - Find stakeholders, especially those who will build on top of the results
- **Senior Rust developer**
  - Review the code and suggest how to rewrite it in an ideomatic way
- **OBS enthusiast**
  - Using [Open Broadcaster Software](https://obsproject.com/) as an example, integrate ailets with external software


## Where to start

After the initial decomposition of the project and grouping of the tickets, there are 5 groups:

- [e2e](https://github.com/olpa/ailets/labels/e2e): end-to-end tools that integrate all the other work
- [playground](https://github.com/olpa/ailets/labels/playground): user interface for running and monitoring ailets
- [extsys](https://github.com/olpa/ailets/labels/extsys): interfaces to external non-AI systems
- [design](https://github.com/olpa/ailets/labels/design): investigate how to implement things
- [actors](https://github.com/olpa/ailets/labels/actors): ailets themselves

I'd start with "e2e" because top-to-bottom is best for this project, and with "actors" to start with the essence as soon as possible. But this is not a strict requirement.

Find a task that you like best, or suggest your own mini-project.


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
