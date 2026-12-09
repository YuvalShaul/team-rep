# Setup

The one-time work. Read this page once, then never again.

Five steps, in order — later ones depend on earlier ones. When you are done, go to [README.md](README.md).

---

## 1. Fork the repository

A **fork** is your own copy of someone else's repository, under your own account. You can do anything in it without affecting the original.

- On the repository page, click **Fork** (top right).
- Click **Create fork**.
- GitHub takes you to your copy. It is named `your-username/team-rep`.

Everything from here happens in **your fork**. If the name at the top of the page is not yours, you are in the wrong place.

---

## 2. Install the pr-reviewer app

The app plays your teammate. Without it, nothing in this exercise happens. On GitHub its name is **yuval-pr-trainer**.

- Open [github.com/apps/yuval-pr-trainer/installations/new](https://github.com/apps/yuval-pr-trainer/installations/new), signed in to your own account.
- If GitHub asks where to install it, choose your own account.
- Choose **Only select repositories**, and pick your fork, `your-username/team-rep`. Not "All repositories".
- The page lists the permissions the app asks for. Two of them matter:

| Permission | Access | Why |
|---|---|---|
| **Pull requests** | Read & write | Lets the app post reviews at all. |
| **Contents** | Read & write | Gives the app write access, so GitHub counts its approval in step 4. |

- Click **Install**.

The app's owner set these permissions. You accept them as they are: there is nothing to tick.

To see what you installed, or to change which repository the app may use: your avatar → **Settings** → **Applications** → **Installed GitHub Apps** → **Configure** beside yuval-pr-trainer.

---

## 3. Clone your fork

**Cloning** downloads the repository onto your machine so you can use `git`.

- On your fork, click the green **Code** button and copy the URL.
- In a terminal, in whatever folder you keep projects in:

```sh
git clone https://github.com/your-username/team-rep.git
cd team-rep
```

Replace `your-username` with your actual username.

### What `origin` means

- Git remembers where it downloaded this from, under the name **`origin`**.
- `origin` points at **your fork** — not the original repository.
- So `git push` sends your work to your fork. Which is what you want.
- Check any time with `git remote -v`.

---

## 4. Protect `main`

`main` holds the finished, agreed version of the project. **Branch protection** is GitHub's way of saying: no changes without a pull request and an approval.

**This is not optional decoration.** Skip it and:

- "Changes requested" is only advice.
- The merge button stays green.
- You can merge straight past the review.

The point of practising is to feel the gate close.

### Where to set it

**Settings → Rules → Rulesets → New ruleset → New branch ruleset**

On some accounts this lives at **Settings → Branches → Add branch protection rule**. Either is fine — same options.

### What to set

- Any name.
- **Enforcement status: Active**.
- Target the **default branch** (`main`).

Then switch on:

- **Require a pull request before merging** — no committing straight to `main`.
- **Require approvals: 1** — the approval the app will give you.
- **Do not allow bypassing the above settings** — without this tick, you as owner are quietly exempt from every rule you just wrote, and none of it means anything.

Save.

From now on, the only route into `main` is an approved pull request. That is the point.

---

## 5. Configure the reviewer

The app reads its instructions from [`.github/reviewer.yml`](reviewer.yml). A working copy is already there, with every option explained in comments. Open it and read it — it is short.

The defaults:

```yml
rounds: 1
merge: never
```

Meaning: request changes once, approve on the next push, leave the merge button to you.

### Two things to know first

**It is read from `main` only.**

- Never from the branch under review.
- That stops a pull request rewriting the rules it is about to be judged by.
- So **editing it inside a pull request changes nothing** until that pull request merges.
- Confusing the first time it happens.

**The format is tiny on purpose.**

- One `key: value` per line.
- Blank lines and `#` comments allowed.
- No indentation, no lists, no quotes.
- Anything else: the app rejects the whole file, reports the line number, and falls back to the defaults.

### What to do now

- Nothing. The file already exists with sensible defaults.
- If you do want to change it later, remember it lives on `main` — which you just protected.
- So you change it the way you change anything else: through a pull request. Good practice.

---

## Done

Setup is finished. Go to [README.md](README.md) and do your first round trip.
