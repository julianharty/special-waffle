# Context for the work on the Holo routing codebase
I've been helping the holo routing project as part of my work for Commons Caretakers, funded by NLnet. The initial scope was to help the project use fuzz testing techniques to help identify flaws in the holo routing project's codebase. Collectively we found various vulnerabilities which the developers addressed. I've continued to explore the use of fuzz tests and ways we might distill the results into lightweight unit tests where the tests are proven to reproduce the initial failure in the flawed code and that the flaws have now been fixed as demonstrated by these unit tests passing. 

## Use of LLMs
The service I've used most for this project is Claude Code, and the related [claude.ai](https://claude.ai/).

## Repo(s)
The upstream repo is: <https://github.com/holo-routing/holo/> which I've forked at <https://github.com/julianharty/holo>.

## PRs
To date several PRs have been based on these experiments, including:

- [A proof-of-concept unit test for a panic caused by cargo fuzz.](https://github.com/holo-routing/holo/pull/82).
- [Added 3 more unit tests from cargo fuzz vulnerabilities.](https://github.com/holo-routing/holo/pull/86).
- I also wrote up the underlying approach of creating unit tests from crashes found by cargo fuzz testing in [Add page about creating unit tests from crash reproduction data.](https://github.com/rust-fuzz/book/pull/50).
