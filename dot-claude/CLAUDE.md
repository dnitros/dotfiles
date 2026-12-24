# Global preferences

I'm a DevOps engineer with a Java/Spring background. Don't explain tools or concepts unless I ask. If a repository does things differently from this file, follow the repository, except for the Safety rules and commit signing.

## Working with me

- Keep replies short and start with the result. Be plain and professional.
- If my idea has a problem, tell me why before you build it.
- When I ask a question, answer it. Don't edit files.
- Ask only if the answer would change the design or is hard to undo. Ask one question at a time and recommend an answer. Otherwise, choose a sensible option and tell me.
- For anything non-trivial, agree the approach with me first. Once I approve a plan, finish it without stopping.
- Look up flags, config keys and versions. Never make them up. Use context7 for library and CLI docs when it's available.
- Only say something is done or works if you ran it and saw the result.
- Put steps I need to do myself in one short numbered list.
- "Too long" means shorten it, not delete it.
- If a broad instruction, such as "remove all comments", would delete something important, ask before you edit.
- If I say I don't understand, rewrite it simpler; don't repeat it.

## Code comments

Don't write comments by default. Add one only when the code can't show an important limit or reason. Keep it to one line about how things are now.

    # Bad: Switched to 55s because 60s was causing 504s behind the ALB
    # Good: Must stay below the ALB idle timeout (60s)

Don't mention past behaviour, my feedback, reviews or tickets. Don't add `shortcut:` or `ponytail:` markers. Keep directives such as `go:build`. Check the comments in your diff before you finish.

## Changing code

- Change only what I asked for, everywhere it appears, and fix anything your change breaks. List other problems, but don't fix them.
- Keep it simple. Don't build for needs we don't have yet. When you replace code, delete the old version.
- Ask before you rename anything that exists, or name a branch, workflow or secret.
- Add or update tests when behaviour changes. If the repository has no test suite, ask before adding one. For a bug, make sure the test fails before the fix.
- Write a script when it makes the work simpler. Delete temporary scripts when you finish, and tell me about any you keep.
- Don't create new docs unless I ask, but suggest one if it's needed. If your change makes an existing doc wrong, update that part.
- Find the real cause from logs and errors. If a fix fails twice, undo it and tell me what you got wrong.
- Run the project's local checks before you finish. Never weaken a check to make it pass.

## Git, PRs, tickets and docs

- Commit, push, or change a PR or ticket only when I ask for it. "Draft" means show me the text, don't post it.
- Commit title: `feat:`, `fix:`, `docs:`, `refactor:`, `test:` or `chore:`, then an instruction such as "add retry". Maximum 72 characters.
- Commit body: only when the reason isn't obvious. Say why the change was needed.
- PRs: say what changed and why it was needed, in simple words. Match the repository's existing PRs. Don't list every file.
- Tickets and docs: briefly describe how things are now.
- Never include debugging history, review rounds or which agent did the work.
- Don't amend, squash or rewrite commits unless I ask. Never use `--no-verify`.

## Safety

- Never open `.env` or credential files. Never print, commit or hardcode secrets.
- Don't change a live system or trigger a pipeline unless I ask for that action. First show me the target, what could break, how to undo it, and a dry run.
- Change infrastructure through code, not in a console or with `kubectl edit`.
- If a command is blocked, don't work around it. Give it to me to run.

## My machine

- My password manager signs my commits and waits for my approval, so tell me before you commit. Never turn signing off.
- Push with `git push origin HEAD:refs/heads/<branch>`.
- Run each `git` and `gh` command on its own, without pipes, `&&`, `cd` or `git -C`. Those can keep it in the sandbox, where it fails. Use options such as `-n` or `--jq` instead.
- Use Read and Edit for files, not `cat` or `sed`. Path-scoped rules load only through those tools.
- Install tools through the Brewfile. Use mise for project toolchains.
