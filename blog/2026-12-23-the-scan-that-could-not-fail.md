---
title: "I planted three secrets. My secret scan stayed green."
slug: the-scan-that-could-not-fail
date: "2026-12-23"
authors: [pascal]
description: "For seven months, every pull request in my SaaS passed a secret scan that had no way to fail. 452 green runs, one wrong subcommand. What detect-secrets really does with a baseline, which of the usual repairs block and which only look like it, and how many public pipelines have the same step."
keywords: [secret scanning, detect-secrets, detect-secrets-hook, secrets baseline, github actions, ci security, pre-commit, gitleaks, devsecops]
tags: [devsecops, cicd, secrets]
image: /img/og/the-scan-that-could-not-fail.png
---

# I planted three secrets. My secret scan stayed green.

An AWS key, a GitHub token and a database password, all invented, committed to a copy of [Runnz](/docs/projects/runnz), my SaaS for trade-fair builders. Then I ran the exact command from its pipeline, the one behind the check called "Secret scan":

```bash
detect-secrets scan --baseline .secrets.baseline
```

Exit code 0. The check would have been green. And the three secrets were now in the baseline, the file that lists what the scan should ignore from then on.

That step had been in the pipeline since May. It ran to the end 452 times and was green 452 times. This is about why it could not be anything else, which repairs work, and why I found the same step in hundreds of public repositories.

<!-- truncate -->

## One tool, two commands

[detect-secrets](https://github.com/Yelp/detect-secrets) works with a baseline: a file with the findings you already know, so that a scan only has to complain about new ones. It has two commands that take this file, and they do opposite things with a new finding.

| | `detect-secrets scan --baseline` | `detect-secrets-hook --baseline` |
|---|---|---|
| A new finding | is added to the baseline | is reported |
| Exit code | 0 | 1 |
| Made for | updating the list | blocking |

None of this is hidden. The README says it in two lines:

> Do you want to add secrets to your baseline? If so, use **`detect-secrets scan`**.
> Do you want to alert off new secrets not in the baseline? If so, use **`detect-secrets-hook`**.

And a comment in the source explains the intention: this scan is there "to re-catalog the secrets in the repository", so it should "favor (and allow) the newly found secrets".

The tool is right. I read `scan --baseline` as "scan and compare with the baseline", and it means "scan and write the baseline". In a pipeline, that is a very quiet mistake: the runner writes the new findings into a file on a machine that is deleted a minute later.

## What 452 green runs had not told me

I ran the command that blocks on the current version of Runnz. It reported **137 findings** that were not in the baseline. The baseline had 15 entries and had not been touched since the day it was created, 26 May.

All 137 were read one by one with Claude Code. Every one was test data: invented bank details and VAT IDs in e-invoice samples, passwords of test users. Two other scanners over the whole history, gitleaks and trufflehog, found no real secret either. So nothing leaked. But that is something I know since December, not something the green check had told me at any point before.

Three things could have made me suspicious.

**The scan never said anything.** 137 new strings that look like secrets went through it, and nobody ever had to explain one. A scanner that never has a false alarm in a growing code base is not precise. It is off.

**The only red runs were not findings.** The history shows 39 failed runs, all in one night in December. For a moment I thought I was wrong. They had never started: GitHub refused the jobs because of a billing problem. In seven months, the only thing that turned this check red was an invoice.

**I had even prepared for the case.** The step had an error message for new secrets and an `exit 1`. Both sat in the branch for a missing baseline. The baseline was there, so that branch never ran.

## The second lock was open too

The same tool was configured as a pre-commit hook, with the right command. The project page on this site said a credential would have to get past that hook first.

On my own machine it was not installed. The configuration file was in the repository, `.git/hooks` was empty. The repository also had `core.hooksPath` set in its local git configuration, and in that case `pre-commit install` refuses to install anything.

So there were two checks for the same risk, both in the repository, both described on this site, and neither one could stop a commit.

## Which repairs block

There are several ways to repair this step, and some of them only look like one. I tried them on a small invented repository with detect-secrets 1.5.0, in three states: nothing changed, a known test password moved down by one line, and the three planted secrets. A check is useful if it stays green for the first two and turns red for the third.

| Step in the pipeline | Unchanged | Line moved | Secrets planted |
|---|---|---|---|
| `scan --baseline` | green | green | **green** |
| `if ! scan --baseline …; then exit 1` | green | green | **green** |
| `scan --baseline`, then `audit --report` | green | green | **green** |
| `detect-secrets-hook --baseline` without file names | green | green | **green** |
| `scan --baseline`, then `git diff --exit-code` | **red** | red | red |
| `scan --baseline`, then the hook | **red** | red | red |
| `git ls-files -z \| xargs -0 detect-secrets-hook …` | green | **red** (123) | red (123) |
| `detect-secrets-hook … $(git ls-files)` | green | **red** (3) | red (1) |

- **The first four can never fail because of a secret.** The `if` waits for an exit code that only comes when the tool crashes. `audit --report` prints a report and is happy with it. The hook without file names checks no files.
- **The next two are always red.** Every scan writes a new timestamp into the baseline, so `git diff` always finds a change, and the hook refuses to work with a baseline that has unstaged changes. A check that is always red gets switched off, and then you are back in the first group.
- **The last two block, but they are red for a moved line as well.** The second one can be fixed: the hook exits with 3 when nothing is new and only line numbers have moved. Behind `xargs` every error becomes 123, so you can no longer tell the two apart. The variant with `xargs` is the one in the README, and for a commit on your own machine it is fine.

This is what runs in Runnz now, shortened:

```bash
mapfile -d '' files < <(git ls-files -z)
code=0
detect-secrets-hook --baseline .secrets.baseline "${files[@]}" || code=$?
if [ "$code" -eq 3 ]; then
  echo "::notice::Nothing new, only line numbers have moved."
  exit 0
fi
exit "$code"
```

The 137 findings had to be sorted before it could go live. The reviewed test data went into the baseline. For IBANs and VAT IDs there is now a pattern that excludes the value itself, not the line or the file, and I checked that a planted key on the same line as an IBAN is still caught.

## Not only my pipeline

I asked GitHub's code search for public workflows that call `detect-secrets scan` with `--baseline`, and sorted what it returned with a script: **768 jobs in 724 repositories**. The question was what in the job could turn red because of a new secret.

| What the job does | Jobs | Repositories |
|---|---|---|
| Runs the scan, looks like a check, and nothing after it can fail | 201 | 193 |
| `if ! detect-secrets scan --baseline …`, a branch that never runs | 131 | 130 |
| Scan plus `audit --report` | 26 | 24 |
| Declared as non-blocking, with `\|\| true` or `continue-on-error` | 99 | 97 |

The first three rows are 358 jobs, nearly half, that look like a gate and are none. The second row is almost entirely one step, copied from project to project. The step names are what stays with me: "Verify no secrets introduced", "fail on new secrets", and scripts that print "No new secrets detected" right after the command, whatever it found.

The other jobs have something that may well work, for example their own comparison of the old and the new baseline. I did not check whether each of those really does.

I am not listing the repositories. Some of them surely have a second scanner or GitHub's own push protection. But it is not a rare slip. It is what happens when a command does something other than its name suggests, and the check looks the same either way.

## Test the check, not only the code

A test that cannot fail is something most of us would notice in a code review. A pipeline step gets less attention, because it is green, and green is what we want to see. The check I was missing takes two minutes:

1. **Open a pull request with an invented secret** and look at whether it turns red. Do the same for every other check that is supposed to block something: a failing test, a vulnerable package, a type error. Build the fake value so that it matches the pattern but belongs to nobody.
2. **Look at the history.** A check that has never been red in months has either never been needed or never worked. From the outside, those look the same. If it was red, read why.
3. **Try both directions.** A check also has to stay green when nothing is wrong, or somebody will switch it off.
4. **Check the machine, not the repository.** `ls .git/hooks` shows whether a hook is installed. A configuration file only shows that somebody meant to.
5. **Repeat it after changes to the pipeline.** The test proves one version of the file.

I do this with product code all the time and had not done it with the pipeline that guards it. I have written about [a rule that was advice where I thought it was a gate](/blog/noticing-is-not-a-control) before. This one was not even advice. It was a green tick.

## Known gaps

- **A secret that is added together with a new baseline passes.** I tried it: the hook compares with the file in the same pull request. What stops that is a person who reads changes to the baseline, and in Runnz that person is me.
- **The hook sees files, not history.** A secret that is added in one commit and removed in the next passes as well, and stays in the history. gitleaks over the history found it in my test. Runnz does not run that in the pipeline yet.
- **The local hook is a matter of discipline.** Nothing in the pipeline can see whether it is installed.

## Scope

The planted secrets were invented and only ever existed in local copies. I did not push them, so the run with the old command is the same command on the same code, but not a run on GitHub. The 452 runs are from 27 May to 23 December 2026. The numbers for other repositories are a snapshot from 22 December: the workflow files that GitHub's code search returned, sorted by a script, with a random sample read to check it. Private repositories, reusable workflows and scripts outside the workflow file are not in it, so a single job may be better than it looks. Runnz is private, so its code is quoted from the repository.
