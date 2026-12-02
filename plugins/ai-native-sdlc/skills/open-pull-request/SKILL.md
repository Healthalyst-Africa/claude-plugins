---
name: open-pull-request
description: Open a pull request for the current branch into the integration branch, with the repository's template, verification evidence and screenshots. Only a person starts this.
disable-model-invocation: true
argument-hint: "[issue number]"
---

# Open a pull request

Opening a pull request publishes work, so do it only when the person asked.
Never merge it, approve it, or push to a protected branch.

## Branches

Read the branch names from the **Branches** section of the repository's
`CLAUDE.md` or `AGENTS.md`. Where none is named, use these defaults:

- **Integration branch:** `dev`, or the repository's default branch when no
  `dev` branch exists.
- **Production branch:** `main`.

## Steps

1. Confirm the branch is a feature branch, not the integration branch, the
   production branch or another protected branch, and that verification ran
   (`/ai-native-sdlc:verify-change`). If it did not, run it first.
2. Choose the base: the integration branch. A change into the production
   branch only ever comes from the integration branch, as its own release
   pull request.
3. Make sure every new or changed screen has a screenshot at desktop and
   mobile widths, saved where the **Screenshots** section of `CLAUDE.md`
   says. If any is missing, take it first. Never commit screenshots unless
   the repository says to.
4. Read the repository's pull request template (`.github/PULL_REQUEST_TEMPLATE.md`,
   or the organisation default) and fill every section from the real work:
   - **Checks run:** the result lines from verification, never a check that
     did not run.
   - **Not checked:** what could not be verified, and why.
   - **Change record:** the `docs/changes/` folder, or "Small fix".
   - **Personal or sensitive data:** tick only if this change handles such
     data in a new way, and link the assessment.
   - **AI assistance:** tick it; the person confirms they understood the
     change before review.
   - **Screenshots:** "Posted to Slack" when step 6 posts them, otherwise
     what the template asks, or "No screen changes".
   - **Manual review**, if the template has it: never tick the box; only a
     person does, after their own review. Write the verifier's and security
     reviewer's findings under it, labelled "Claude's self-review".
   - Link the issue with `Closes #<number>` when `$ARGUMENTS` or the branch
     names one.
5. Show the title and body. After the person confirms, push the branch with
   `git push -u origin <branch>` and run
   `gh pr create --base <integration branch> --title "<title>" --body-file <file>`.
   The title follows Conventional Commits, for example
   `feat(scheduling): appointment reminders`.
6. If the **Screenshots** section of `CLAUDE.md` names a Slack channel and a
   Slack connector is available, post the screenshots there once the pull
   request is open: upload each image to that channel, with one short
   message written for people who are not technical. Say what changed for
   the people who use it, on which screen or page, and link the pull
   request. No code, file names, branch names or jargon, and never a real
   person's details. Then delete the local copies. Without a connector,
   leave the files where they are and tell the person, so they can post
   them.
7. Report the pull request link and where the screenshots went. The checks
   run on it; the person merges.
