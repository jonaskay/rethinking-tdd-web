---
---

## What's not working?

### Agents produce more than we can review

When we let AI generate requirements, tests, and code without humans validating every single line of output, we enter a world where we cannot tell which parts of the output have verified human intent behind them and which parts are something the AI came up with. Often, agents end up making the right judgement calls about the details. But many times, these decisions are wrong, and as these wrong decisions pile up, we end up limiting our ability to introduce changes to our software, as we must either work around implementation details that were never needed or constantly go down rabbit holes about the "who", "why", and "when" of the decisions behind the things we want to change.

### Specs and code need a bridge

Requirements written in natural language do not require programming knowledge but contain ambiguities and result in walls of text that are hard for anyone to truly validate. Also, documentation inevitably drifts from code, as we can deploy new code even when it's in contradiction with its documentation. But even if you know how to read code, understanding a feature by reading its implementation logic is easier said than done: outside of trivial cases, the functionality of different features is sprinkled across multiple files, classes, and functions. Automated tests show how things come together, distinguish business rules from implementation details, and alert us when we try to deploy code that goes against those rules.

### TDD and agents are not a natural fit

TDD with agents takes a bit of thought: if we let the agent generate tests for us, we end up with a lot of them, and many of them might not validate anything of importance. This means we need to read through all of them to trust them, and there is plenty to read. If we write the tests ourselves, everything works great until we hit the level of unit tests, where we struggle to delegate meaningful amounts of work to agents. After all, once you have written a unit test for a function, how much faster would it be to prompt an agent to implement it rather than just write the necessary code yourself?

## How do we reorient ourselves?

### Scenario and requirements catalogs

TDD provided us with the tools to move from happy paths to edge cases, but it offered very little support for thinking about what those edge cases should be. Automated tests gave us regression checks for the known paths, but TDD never gave us a framework for exploring which paths we are missing. AI is the tireless teammate that can help us catch those things we tend to miss. A scenario and requirements catalog is an AI-maintained document that tracks the progress of our feature and serves as the basis for writing our tests.

### Review as you go

We don't expose ourselves to massive numbers of test cases to review at once. Instead, we tackle scenarios one by one through integration tests, making sure we understand what's happening. As we move on to new scenarios, we modify them to course-correct our agents and prevent our test suites from growing unmanageably large. As humans, we review every single integration test case, but not necessarily the test code or its corresponding implementation code.

### Catching incomplete test suites

Integration-only testing will result in test suites that run slowly and require constant maintenance. After all the integration test cases pass and our feature is ready, we let the agent generate the missing lower-level test cases based on the details that were captured in the scenario and requirements catalog but didn't make it into any of the integration tests. We review all the tests to make sure they capture meaningful decisions about requirements rather than simply maximize test coverage without meaningfully improving regression protection.

### And more

* Many features are, deep down, the same thing with a different coat of paint. This means there are also testing strategies that you can and should learn to move through those features quickly and reliably.
* Most codebases end up with more than just one test suite for unit tests and another for integration tests. There are certain types of tests that we can and cannot include in each of those suites to keep things manageable. To know how to guide our agents, we need to know how to think about testing layers.
* Code produced by agents isn't always as clean as we hope, or we might realize that we need to extract patterns from the existing code. By moving from scenario to scenario, we have a way to see what's happening in our codebase even when we don't write the code ourselves.

---
