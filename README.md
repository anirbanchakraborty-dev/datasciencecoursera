<div align="center">

<a href="HelloWorld.md"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/anirbanchakraborty-dev/anirbanchakraborty-dev/output/repo-datasciencecoursera-banner-dark.svg"><img alt="datasciencecoursera, the course repository of The Data Scientist's Toolbox. Beside the description, the heading of HelloWorld.md is typed as Markdown source and then shown rendered." src="https://raw.githubusercontent.com/anirbanchakraborty-dev/anirbanchakraborty-dev/output/repo-datasciencecoursera-banner-light.svg" width="100%"></picture></a>

[HelloWorld.md](HelloWorld.md) · [The assignment](#the-assignment) · [The companion fork](#the-companion-fork)

</div>

This repository is the course project of *The Data Scientist's Toolbox*, the first course of the Data Science Specialization that Johns Hopkins University offers on Coursera. The course introduces the tools a data analyst works with every day, and Git and GitHub are among the first of them, so its project is a small, complete round trip through both.

## The assignment

The project asks for three things, and this repository records each of them.

- A repository on GitHub named `datasciencecoursera`, which is this one.
- A Markdown file named `HelloWorld.md`, committed and pushed to it, holding a level-two heading. Here that file is [`HelloWorld.md`](HelloWorld.md), and its one line, `## This is a markdown file`, renders on GitHub as a heading.
- A fork of the course's `datasharing` repository into the same account, which is the companion fork below.

```mermaid
flowchart LR
  local["HelloWorld.md written locally"] -->|"git add, git commit"| commit["a commit on main"]
  commit -->|"git push"| repo["datasciencecoursera on GitHub"]
  upstream["jtleek/datasharing"] -->|"fork"| fork["datasharing in this account"]
```

## The companion fork

The `datasharing` fork sits beside this repository on the same profile. It belongs to Jeff Leek, one of the course's instructors, and it is a guide to handing data to a statistician in a form that can be analysed without guesswork: the raw data, a tidy data set, a code book describing every variable, and the exact recipe that turns the first into the second. The fork carries that guide unchanged, since the assignment asks only for the fork itself.
