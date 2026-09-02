# team-rep — practise the pull request round trip

This repository is a practice ground for the single most common thing you do on
a team that uses GitHub: **the pull request round trip.**

You write some work on a branch. You open a pull request. A teammate reviews it
and asks for changes. You push a fix. They approve. You merge, tidy up, and go
back to `main` for the next piece of work.

That loop is the whole job. The trouble is that you cannot practise it alone —
it needs a teammate to review you, and a teammate who is available whenever you
feel like practising at 11pm does not exist.

So this repository has one installed: a GitHub App called **pr-reviewer** that
plays the part. It watches your pull requests and reviews them about ten
seconds after you push. It asks for changes, then approves, then optionally
merges — exactly like a real reviewer, with one exception:

> **It never reads your code.** Not a single line. It is a metronome, not a
> critic. It cannot tell a real fix from an empty commit, and it will never
> comment on what you actually wrote.

That sounds like a limitation, and for learning to write good code it is. But
you are not here to learn to write good code. You are here to build the
*muscle memory* of the round trip — the commands, the order, the waiting, the
tidying up — until it stops taking any thought at all.

**First time here?** Do [SETUP.md](SETUP.md) first — forking, installing the
app, cloning, and protecting `main`. It takes about ten minutes and you only
ever do it once. Then come back here.

---

# The round trip

This is the part to come back to. Do it until you stop needing to.

Everything below happens in your local clone, in a terminal, in the `team-rep`
folder.

## 1. Start from an up-to-date `main`

```sh
git switch main
git pull
```

`git switch main` moves you onto the `main` branch. `git pull` downloads
anything that has landed on `main` since you last looked and updates your copy.

Always start here. Branching off a stale `main` is how people create conflicts
for themselves.

## 2. Make a branch

```sh
git switch -c add-greeting
```

`git switch -c` means "switch to a new branch, creating it" — `-c` for create.
`add-greeting` is a name you choose; name it after the work, in a few words
with dashes.

A **branch** is a private line of work. Nothing you do on it touches `main`
until a pull request merges it. This is why teams can work on ten things at
once without standing on each other.

## 3. Do some work and commit it

Change a file. Create one. It genuinely does not matter what — the app is not
going to read it.

```sh
git add .
git commit -m "Add a greeting"
```

`git add .` stages everything you changed — it tells git "these are the changes
I want in my next commit". `git commit` then records them permanently, with a
message describing what you did. The message is written for other humans, so
write it as one: what changed, and why.

## 4. Push the branch to GitHub

```sh
git push -u origin add-greeting
```

`push` uploads your branch to `origin` — which, remember, is **your fork**.
`-u` links your local branch to the uploaded one, so from now on, on this
branch, a bare `git push` is enough.

Git will print a link back to you: `Create a pull request for 'add-greeting'`.
That is the next step.

## 5. Open the pull request

Click that link, or go to your fork on GitHub and press the **Compare & pull
request** button that has appeared. Give it a title, and press **Create pull
request**.

> **⚠️ Check the base repository first — this catches almost everyone.**
>
> Because your repository is a fork, GitHub helpfully assumes you want to
> contribute your changes back to the **original** project, and pre-fills the
> box on the left with **someone else's repository**.
>
> That is not what you want. Look at the two dropdowns at the top of the page:
>
> ```
> base repository: original-owner/team-rep  ←  wrong, change this
> head repository: your-username/team-rep
> ```
>
> Change the **base repository** to **your own fork** (`your-username/team-rep`)
> and the **base** branch to `main`. If you get this wrong, you have proposed
> changes to a stranger's project, and your app — which is installed on *your*
> fork — will never see the pull request and will never review it.

## 6. Wait about ten seconds

The reviewer wakes up when the pull request opens and posts its review roughly
ten seconds later. Refresh the page.

With the default settings you will get **Changes requested** — a red mark, and
the merge button disabled. That is correct. That is the gate you set up.

*(Draft pull requests are ignored until you mark them ready for review — the
same as a real reviewer, who does not want to look at unfinished work.)*

## 7. Push a fix

In real life you would now read the review, fix what was raised, and push.

Here there is nothing to fix, because there was no real feedback. Rather than
inventing a fake change, the honest way to say "here is my next round" is an
empty commit:

```sh
git commit --allow-empty -m "Address review feedback"
git push
```

`--allow-empty` lets you record a commit that changes no files. Git normally
refuses, on the sensible grounds that you probably did not mean it. Here you
do: it is a deliberate marker that a round has passed, and it keeps the shape
of the loop honest rather than padding the repository with junk edits.

The push wakes the reviewer again. Ten seconds later, refresh.

## 8. Get approved and merge

This time you get **Approved**, and the merge button turns green.

Press **Merge pull request**, then **Confirm merge**. Your branch's work is now
part of `main`.

*(If you set `merge:` to something other than `never` in `reviewer.yml`, the
app presses this button for you and the pull request is already merged by the
time you look. See [reviewer.yml](reviewer.yml).)*

## 9. Tidy up

GitHub offers a **Delete branch** button right after merging. Press it. The
branch has served its purpose; leaving it behind is how repositories end up
with three hundred dead branches.

Then, locally:

```sh
git switch main
git pull
git branch -d add-greeting
```

`git pull` brings down the merge you just did, so your local `main` matches
GitHub again. `git branch -d` deletes your local copy of the branch — the `-d`
is deliberately fussy and will refuse if the branch was never merged, which is
a safety net worth having.

You are back where you started in step 1, one piece of work further on. That is
the round trip.

---

# The two escape hatches

Sometimes you do not want to walk the whole loop — you are testing something,
or you want to jump straight to the end. Two **labels** on a pull request
override the configured behaviour for that one pull request:

| Label | Effect |
|---|---|
| `reviewer:approve` | Approve immediately, whatever `rounds` says. |
| `reviewer:request-changes` | Request changes, whatever `rounds` says. |

Add one from the **Labels** box on the right of the pull request page. The app
wakes on the label being added and acts within about ten seconds.

The prefix is there so that ordinary labels — `bug`, `documentation`,
`good first issue` — do not accidentally trigger anything.

These labels beat the config file, which beats the built-in defaults:

```
built-in defaults  <  .github/reviewer.yml  <  a label on one pull request
```

Same idea as `git config`: the more specific setting wins.

---

# When nothing happens

Almost every problem is one of these five. Work down the list.

**Nothing at all happens on the pull request.**

1. **The app is not installed on this repository.** Check
   **Settings → Integrations → Applications**. If you installed it on a
   different repository, or on the original project instead of your fork, it
   cannot see this pull request.
2. **The pull request is against the wrong repository.** Look at the top of the
   pull request page. If it says `original-owner/team-rep`, you hit the fork
   trap in step 5 — the app is installed on your fork, and this pull request is
   not in your fork. Close it and open a new one with the base set correctly.
3. **The pull request is a draft.** Drafts are ignored on purpose. Press
   **Ready for review**.
4. **You have not waited long enough.** Reviews take about ten seconds, and the
   page does not update itself. Refresh.

**The review appeared, but the merge button is still blocked after an
approval.**

5. **The app is missing the Contents: Read & write permission.** This is the
   one that catches people. Branch protection requires an approval "from a
   reviewer with write access", and without Contents write GitHub does not
   count the app as one. The approval sits on the page looking completely
   normal while the merge stays blocked, and nothing tells you why. Fix it at
   **Settings → Integrations → Applications → pr-reviewer → Configure** and
   grant Contents: Read & write. The block clears immediately — you do not need
   a new review.

**Your changes to `reviewer.yml` are being ignored.**

6. **The file is in the wrong place.** It must be exactly
   `.github/reviewer.yml`, at the top level of the repository.
7. **You edited it inside a pull request.** The app always reads the config
   from your **default branch** (`main`), never from the branch under review —
   so that a pull request cannot rewrite the rules it is about to be judged by.
   Your edit takes effect once the pull request is merged, and not one moment
   before.
8. **The file has a syntax error.** The parser accepts one `key: value` per
   line, blank lines, and `#` comments — nothing else. No indentation, no
   lists, no quotes, no unknown keys. One bad line rejects the entire file and
   the app silently falls back to its defaults.

**Everything works, but nothing feels like it matters** — you can merge without
an approval, and "changes requested" does not stop you.

9. **`main` is not protected**, or it is protected but you left
   **"do not allow bypassing"** unticked, which quietly exempts you from your
   own rules. Go back to step 4 of [SETUP.md](SETUP.md).
