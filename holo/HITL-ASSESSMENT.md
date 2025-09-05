# Human-In-The-Loop Assessment

## Context
I'm the [human in the loop](https://en.wikipedia.org/wiki/Human-in-the-loop) in this experiment. Here are my observations and thoughts on the experiences of using Claude Code and other LLM-based services.

## Observations
Claude Code was able to produce results and generated three unit tests for the BGP protocol. Sadly, it did not attempt to test any other protocols, nor did it analyse the crashes that I'd referenced in my instructions. Nor did it investigate more recent additions to the codebase where fuzz targets were added for more protocols. I would have liked to see it address all these 3 omissions and it should then have been able to create more unit tests rather than leaving these for others to do.

There's scope to also devise a fuzz testing strategy that identifies additional areas of the holor routing codebase such as parsing of composite parts of complete network requests.

An in-depth understanding of the protocols may also facilitate fuzz testing in greater depth rather than simply applying random input to all fields concurrently e.g. by pinning some fields. Something akin to <https://github.com/servo/rust-url/commit/08a326820a4a54d6a9730ecabd590942fc6b66dc> and/or <https://github.com/rust-fuzz/book/blob/master/src/cargo-fuzz/structure-aware-fuzzing.md> for example? It's To Be Determined (TBD) whether doing so would be more effective and/or efficient than the current approach.

## Outcomes
The experiences of using Claude Code in particular inspired experiments for two more projects:

1. The example repo in the `cargo fuzz`book's tutorial: <https://github.com/servo/rust-url> where I created a unit test for one of the crashes found by `cargo fuzz` when the codebase was vulnerable.
2. Another project I'm helping: <https://gitlab.com/sequoia-pgp/sequoia> where I'm experimenting with devising a strategy for using fuzz testing for that project's codebase.

## Thoughts
The developers of <https://github.com/servo/rust-url> created a comprehensive set of unit tests after flaws were found using `cargo fuzz`. They also discussed and found more general flaws e.g. in <https://github.com/servo/rust-url/issues/397> and endeavoured to address the more general flaw. I'd like to explore whether LLMs can search for and discover more general flaws and then create automated tests to test their hypotheses. Note: the LLMs may also be able to fix the flaw(s) which is also key - my focus here is on the testing aspects.

