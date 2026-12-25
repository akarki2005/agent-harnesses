# learning

A template that turns a coding agent into a strict tutor for one subject, over weeks or months. It works for university courses and self-study.

A topic counts as known only after two right answers on different days, to different questions, at least one without a hint. Known topics get retested, and a miss sends them back to learning. Every answer is logged in `progress.md`, and all scores are computed from that log.

The tutor never writes or solves graded work.

To start, follow [SETUP.md](SETUP.md).

| File | Contents |
| --- | --- |
| `AGENTS.md` | the tutor's rules and commands |
| `CLAUDE.md` | imports `AGENTS.md` for Claude Code |
| `subject.md` | the subject, dates, sources and rules |
| `progress.md` | topics and the answer log |
| `materials/` | course files and saved copies of public sources |
| `mocks/` | mock exams and checkpoints, with marking |
