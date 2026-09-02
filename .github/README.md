# team-rep

Practise the pull request round trip on your own.

**First time here? Do [SETUP.md](SETUP.md) first.** Ten minutes, once, ever.

---

## What this repository is

- A practice ground. Nothing in it is real work.
- What you practise is **the round trip**: branch → commit → pull request → review → fix → approval → merge → tidy up.
- That loop is most of the job on a team that uses GitHub.
- It normally needs a teammate to review you. Teammates are not available at 11pm.

So this repository has a stand-in: a GitHub App called **pr-reviewer**.

## What the reviewer does

- Wakes up when you open a pull request or push to one.
- Posts its review about **10 seconds** later.
- Requests changes, then approves, and can merge for you.
- Ignores draft pull requests until you mark them ready.

## What it does not do

> **It never reads your code.** Not one line.

- It cannot tell a real fix from an empty commit.
- It will never comment on what you actually wrote.

It is a metronome, not a critic. You are here to build muscle memory for the moves — not to get feedback on code.

---

# The round trip

The part to come back to. Do it until you stop needing to.

Everything below runs in a terminal, in your local `team-rep` folder.

## 1. Start from a fresh `main`

```sh
git switch main
git pull
```

- `git switch main` — move onto the `main` branch.
- `git pull` — download anything new on `main` and update your copy.
- Always start here. Branching off a stale `main` creates conflicts for yourself later.

## 2. Make a branch

```sh
git switch -c add-greeting
```

- `-c` means *create*: switch to a new branch, making it as you go.
- `add-greeting` is your name for it. Name it after the work, lowercase, dashes.
- A **branch** is a private line of work. Nothing on it touches `main` until a pull request merges it.
- This is how a team works on ten things at once without collisions.

## 3. Commit some work

Change a file. Create one. It does not matter what — nothing will read it.

```sh
git add .
git commit -m "Add a greeting"
```

- `git add .` — stage your changes. "These are the ones I want in the next commit."
- `git commit -m` — record them permanently, with a message.
- The message is for other humans. Say what changed and why.

## 4. Push the branch

```sh
git push -u origin add-greeting
```

- `push` uploads the branch to `origin` — **your fork**.
- `-u` links the two, so a bare `git push` is enough from now on.
- Git prints a link back: *Create a pull request for 'add-greeting'*. That is step 5.

## 5. Open the pull request

- Click the link git printed, or press **Compare & pull request** on your fork.
- Give it a title.
- **Check the base repository** — see the warning below.
- Press **Create pull request**.

> ### ⚠️ The fork trap
>
> This catches almost everyone once.
>
> - Your repository is a fork, so GitHub assumes you want to contribute back to the **original** project.
> - It pre-fills the left-hand box with **someone else's repository**.
>
> ```
> base repository: original-owner/team-rep   ←  wrong, change this
> head repository: your-username/team-rep
> ```
>
> - Set **base repository** to your own fork, and **base** to `main`.
> - Get it wrong and you have proposed changes to a stranger's project.
> - Your app is installed on *your* fork, so it will never see the pull request and never review it.

## 6. Wait ~10 seconds, then refresh

- You get **Changes requested** — a red mark, merge button disabled.
- That is correct. That is the gate you built in setup.

## 7. Push a fix

Normally you would read the review, fix what was raised, and push.

Here there is nothing to fix — there was no real feedback. So record an empty commit instead of inventing a fake change:

```sh
git commit --allow-empty -m "Address review feedback"
git push
```

- `--allow-empty` records a commit that changes no files.
- Git normally refuses, assuming you did not mean it. Here you do.
- It is an honest marker that a round has passed, rather than junk edits padding the repo.
- The push wakes the reviewer again. Wait 10 seconds, refresh.

## 8. Get approved, then merge

- This time: **Approved**, and the merge button turns green.
- Press **Merge pull request**, then **Confirm merge**.
- Your work is now part of `main`.

If you set `merge:` to anything but `never` in [reviewer.yml](reviewer.yml), the app presses that button for you.

## 9. Tidy up

On GitHub:

- Press **Delete branch**, offered right after the merge.
- The branch has done its job. Leaving it is how repos end up with 300 dead branches.

Locally:

```sh
git switch main
git pull
git branch -d add-greeting
```

- `git pull` — bring down the merge, so your `main` matches GitHub again.
- `git branch -d` — delete your local copy of the branch.
- `-d` is deliberately fussy: it refuses if the branch was never merged. Useful safety net.

You are back at step 1, one piece of work further on. That is the round trip.

---

# Escape hatches

Two **labels** override the configured behaviour, for one pull request only.

| Label | Effect |
|---|---|
| `reviewer:approve` | Approve now, whatever `rounds` says. |
| `reviewer:request-changes` | Request changes, whatever `rounds` says. |

- Add one from the **Labels** box on the right of the pull request.
- The app wakes on the label and acts within ~10 seconds.
- The `reviewer:` prefix means ordinary labels — `bug`, `documentation` — trigger nothing.

**Precedence**, weakest to strongest:

```
built-in defaults  <  .github/reviewer.yml  <  a label on one pull request
```

Same idea as `git config`: the more specific setting wins.

---

# Troubleshooting

## Nothing happens at all

- **The app is not installed here.** Check **Settings → Integrations → Applications**. Installing it on the original project instead of your fork is a common slip.
- **The pull request is against the wrong repository.** If the top of the page says `original-owner/team-rep`, you hit the fork trap. Close it and open a new one with the base set correctly.
- **It is a draft.** Drafts are ignored on purpose. Press **Ready for review**.
- **You have not waited.** Reviews take ~10 seconds, and the page does not refresh itself.

## Approved, but the merge button is still blocked

- **The app is missing Contents: Read & write.** This is the one that catches people.
- Branch protection needs an approval *from a reviewer with write access*. Without Contents write, GitHub does not count the app as one.
- The approval sits there looking completely normal. Nothing tells you why the merge is blocked.
- Fix at **Settings → Integrations → Applications → pr-reviewer → Configure**.
- The block clears immediately. You do not need a new review.

## Changes to `reviewer.yml` are ignored

- **Wrong path.** It must be exactly `.github/reviewer.yml`.
- **You edited it inside a pull request.** The app reads the config from your **default branch** (`main`) only, never from the branch under review — so a pull request cannot rewrite the rules it is judged by. Your edit takes effect when that pull request merges, not before.
- **Syntax error.** The parser takes one `key: value` per line, blank lines, and `#` comments. Nothing else. One bad line rejects the whole file and the app falls back to its defaults.

## It all works, but nothing feels like it matters

You can merge without an approval, and "changes requested" does not stop you.

- **`main` is not protected**, or
- **"Do not allow bypassing" is unticked** — which quietly exempts you from your own rules.

Go back to [SETUP.md, step 4](SETUP.md).
