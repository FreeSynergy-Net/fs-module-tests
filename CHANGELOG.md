# Changelog

Version = tag.

## Unreleased

- (30.12., AI-written, Claude Sonnet 5.5; Added) The field `subject` of the kind `test-cases`: empty means the free function named like the case; `Type::method` names a method or constructor whose rows expect a verdict (`r:ok`, `r:err`, `r:some`, `r:none`), as the generator of fs-operator-tests reads it.
- (29.12., AI-written, Claude Sonnet 5.5; Added) The first head: the kinds `test-cases` (title, program, crate, file, kind of test, rows, a referenced hand-written file, the generated file), `test-rows` (name, inputs, expected), `test-suites` (title, cases, profile) and `test-results` (case, run, outcome, duration, time, findings); no natives yet.
