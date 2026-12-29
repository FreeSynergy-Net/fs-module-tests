# fs-module-tests

The tests module of FreeSynergy: test cases, their rows, suites and results as object kinds on the shared object layer. A case names what it tests (program, crate, file) and holds a table of rows; a suite groups cases and names a profile; a result links a case to a run of the build module. A later head writes a suite into a marked, generated test file and checks that no such file was edited by hand. Running tests is the build module (local) or the runners module.

Status: a sheet module (data mode), first head: the four kinds. See CHECKLIST.md.

Parts of this project are written with the help of an AI (Claude); see the FreeSynergy organization for the rules.
