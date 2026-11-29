# Contributing Guide

[简体中文](CONTRIBUTING.md)

Contributions are welcome: improve questions and follow-ups, correct technical errors, or add examples that help readers try the skills. If you run into a problem, you can [open an issue](https://github.com/Hazenix/interview-prep-skills/issues/new) with the skill name, input, actual output, and expected output. Use fictional or sanitized materials to reproduce the problem.

## What to change

| What you want to change | Where to change it |
| --- | --- |
| Trigger conditions, interview flow, or question-set rules | `SKILL.md` in the relevant skill directory |
| Technical topics, coding questions, interviewer styles, or scoring rules | `references/` in the relevant mock interview skill |
| Installation instructions, usage, or examples | [Chinese README](README.md), [English README](README.en.md), or [examples](docs/examples.md) |

## How to check your changes before submitting

- **Questions or follow-ups:** Try the change with a fictional experience. Check that the interviewer follows up on a specific decision in the candidate's answer. For framework versions or technical facts that are easy to confuse, state the applicable scope and link to official documentation.
- **Mock interview flow:** Check that each turn asks only one question and that scores cite the candidate's actual answers. Mark skipped topics as not assessed.
- **Resume question generation:** Use the same resume bullet to generate both a questions-only set and a set with answers. Project materials should be used only to fill in answers. Implementation details found only in those materials should not appear in questions or follow-ups.
- **Installation instructions or directory structure:** Check that each directory name matches the `name` in its `SKILL.md`, and that every relative reference in a skill resolves within its own directory. If you change installation steps, update both the Chinese and English READMEs.

In your PR, explain which skill you changed, what problem you solved, and which input you used to verify the change. Do not submit real resumes, company project code, account credentials, or personal question sets generated under `./resume/`.
