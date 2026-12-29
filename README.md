# PDF Editor Arena

An open set of tests for **PDF editors**. It gives an editor a task on a PDF ("change this
word", "redact this name", "fill this form"), takes the file the editor saves, and grades that
file automatically.

It grades the **saved file**, not the editor's screen. So the grading is the same whether a
script did the task or a person clicked through a desktop editor.

It's inspired by [PDF Arena](https://pdf-arena.com/en/), which compares PDF viewers'
rendering engines. This is a separate project, not part of PDF Arena or endorsed by it.

Nothing is built yet. The plan is in [docs/PLAN.md](docs/PLAN.md).

## Rules it keeps

- **Made-up test files only.** A script makes them from a seed, so every round gets new ones
  and nobody can tune an editor to them. Real-world files come only from public collections.
  They're downloaded from a list with checksums and never copied in here.
- **Independent graders.** Several PDF readers that share no code judge each result. One
  reader being wrong can't pass or fail an editor on its own.
- **Everything open:** the test files, the graders, the scores and how they're worked out.
  Anyone can rerun a round and get the same answer.
- **Who runs it is said plainly.** The arena is run by the maker of
  [KanzonasPDF](https://github.com/keithlyding/KanzonasPDF), one of the editors tested.
  KanzonasPDF is graded exactly like every other editor, and its failures are shown like anyone
  else's.
- **"Can't do it" is not "did it wrong".** An editor without a feature gets N/A for that test,
  shown apart from failures.

## License

[MIT](LICENSE), maintained by the PDF Editor Arena contributors. Each adapter is a separate
program and keeps its own license; tools the graders run (such as MuPDF, Poppler, qpdf and
veraPDF) keep theirs.
