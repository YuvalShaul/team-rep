# Setup — do this once

This page is the one-time work: fork the repository, install the reviewer app,
get a copy on your computer, and lock `main` so the reviews actually matter.

You should only ever need to read this page once. When you are done, go to
[README.md](README.md) — that is the page you will come back to every time you
want to practise.

Work through the five steps in order. Later steps depend on earlier ones.

---

## 1. Fork the repository

A **fork** is your own copy of somebody else's repository, living under your
own GitHub account. You can do whatever you like in it without affecting the
original.

On the repository's page on GitHub, click **Fork** (top right), then
**Create fork**. GitHub takes you to your new copy. Its name will look like
`your-username/team-rep` instead of the original owner's name.

Everything from here on happens in **your fork**. If the name at the top of the
page is not yours, you are in the wrong place.

---

## 2. Install the pr-reviewer app on your fork

The app is what plays your teammate. It watches your pull requests, asks for
changes, and then approves them. Without it installed, nothing in this
exercise happens at all.

Install it on **your fork only** — not on "all repositories".

When GitHub asks which permissions to grant, the app needs **two**, and the
second one is the one people miss:

| Permission | Setting | Why |
|---|---|---|
| **Pull requests** | Read & write | Lets the app post reviews at all. Without it you will never see a review. |
| **Contents** | Read & write | Lets the app merge for you if you ask it to — **and**, less obviously, makes GitHub count its approval as a real approval from someone with write access. |

That second reason is worth reading twice. In step 4 you are going to tell
GitHub that `main` requires one approving review "by reviewers with write
access". If the app only has Pull requests write, its approval will appear on
the pull request looking perfectly normal, but the merge button will stay
blocked and nothing will explain why. Granting Contents: Read & write fixes it
immediately, without needing a new review.

If you already installed the app and skipped this, you can change it later:
**Settings → Integrations → Applications → pr-reviewer → Configure**.

---

## 3. Clone your fork to your computer

**Cloning** downloads the repository onto your machine so you can edit files
and use `git` commands.

On your fork's page, click the green **Code** button and copy the URL. Then, in
a terminal, in whatever folder you keep projects in:

```sh
git clone https://github.com/your-username/team-rep.git
cd team-rep
```

Replace `your-username` with your actual GitHub username.

Git remembers where it downloaded this from, under the name **`origin`**.
`origin` now points at **your fork**, not at the original repository. That
matters later: when you `git push`, your work goes to your fork, which is
exactly what you want. You can check at any time with:

```sh
git remote -v
```

---

## 4. Protect `main`

`main` is the branch that holds the finished, agreed-upon version of the
project. **Branch protection** is GitHub's way of saying "you may not just
shove changes into `main` — they have to go through a pull request and get
approved first."

This step is not optional decoration. Without it, a "changes requested" review
is only advice: the merge button stays green and you can merge straight past
it. The whole point of practising is to feel the gate close, so set it up
properly.

In **your fork**, go to **Settings → Rules → Rulesets → New ruleset →
New branch ruleset** (on some accounts this lives under **Settings → Branches →
Add branch protection rule** — either is fine, the options are the same).

Give it any name, set **Enforcement status** to **Active**, target the
**default branch** (that is `main`), and switch on:

- **Require a pull request before merging** — no committing directly to `main`.
- **Require approvals: 1** — one approving review before the merge button
  unlocks. This is the approval the app will give you.
- **Do not allow bypassing the above settings** — without this tick, you, as
  the repository owner, are quietly exempt from every rule you just made, and
  everything above stops meaning anything.

Save it.

From now on, the only way anything reaches `main` is through an approved pull
request. That is the point.

---

## 5. Configure the reviewer

The app reads its instructions from a file in your repository:
[`.github/reviewer.yml`](reviewer.yml). A working copy is already there, with
every option explained in comments. Open it and read it now — it is short.

The defaults are a sensible starting point:

```yml
rounds: 1
merge: never
```

That means: ask for changes once, then approve on the next push, and leave the
final merge button for you to press.

Two things to know about this file before you touch it:

- **It is read from your default branch (`main`) only** — never from the branch
  you are working on. That is deliberate: it stops a pull request from
  rewriting the rules it is about to be judged by. The practical consequence is
  that **editing `reviewer.yml` inside a pull request changes nothing** until
  that pull request is merged. Confusing the first time it happens.
- **The format is tiny on purpose.** One `key: value` per line, blank lines and
  `#` comments allowed. No indentation, no lists, no quotes. Anything else and
  the app rejects the whole file, tells you the line number, and falls back to
  the defaults.

Since the file already exists with good defaults, the easiest thing is to
change nothing at all for now. If you do want to change it, note that it lives
on `main` — which you just protected — so you will have to change it the same
way you change anything else: through a pull request. Which is good practice.

---

## Done

Setup is finished. Go to [README.md](README.md) and do your first round trip.
