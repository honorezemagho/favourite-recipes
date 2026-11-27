# Our Recipe Book

A collection of favourite recipes built by the class — one pull request at a time.

## Recipes

- [Chocolate Chip Cookies](recipes/chocolate-chip-cookies.md)
<!-- ADD YOUR RECIPE LINK HERE -->

---

> 📖 Before opening your PR, read the [example pull request](.github/PULL_REQUEST_EXAMPLE.md) to see exactly what a good one looks like.

---

## How the Team Works Together

There is one copy of the project per team. Here is how it flows:

```
Instructor's repo on GitHub  ← the original
        │
        │  Step 1: Team lead forks it once
        ▼
Team lead's copy on GitHub   ← your team works here
        │
        │  Steps 2–10: each teammate adds their recipe via a pull request
        ▼
Team lead merges all recipes into the team copy
        │
        │  Final step: Team lead sends everything to the instructor
        ▼
Instructor's repo on GitHub  ← the final destination
```

There are two sets of instructions below:
- **Team Lead** — you do the setup and the final submission
- **Teammates** — you add your recipe and review others

---

---

# Instructions for the Team Lead

---

## At the Beginning (do this once)

---

### Step 1 — Fork the instructor's repository

Forking means making your own copy of the instructor's project on GitHub.

1. Go to the instructor's repository URL on GitHub
2. Click the **Fork** button in the top-right corner
3. GitHub asks you where to fork it — choose your personal account
4. Wait a few seconds. GitHub creates a copy under your account

✅ You now have your own copy at:
`https://github.com/YOUR-GITHUB-USERNAME/our-recipe-book`

> **Example:** If your GitHub username is `sara-dev`, your fork is at:
> `https://github.com/sara-dev/our-recipe-book`

---

### Step 2 — Invite your teammates as collaborators

Your teammates need permission to push to your fork.

1. Go to your fork on GitHub
2. Click **Settings** (top menu of the repo)
3. Click **Collaborators** in the left sidebar
4. Click **Add people**
5. Type each teammate's GitHub username and click **Add**
6. Repeat for every teammate

✅ Each teammate will receive an email from GitHub with an invitation link.
They must click **Accept invitation** before they can push anything.

---

### Step 3 — Share your fork URL with the team

Send your fork URL to all teammates. They will clone from your fork, not the instructor's.

> **Example message to send:**
> "Here is our team repo: `https://github.com/sara-dev/our-recipe-book`
> Accept the GitHub invitation in your email, then follow the teammate instructions in the README."

---

## At the End (do this after all teammates have merged their recipes)

---

### Final Step — Open a pull request to the instructor's repo

This sends all your team's work to the instructor in one pull request.

1. Go to your fork on GitHub
2. Click the **Contribute** button (just above the file list)
3. Click **Open pull request**
4. Make sure it says: `base: instructor's repo ← compare: your fork`
5. Fill in the PR description:
   - List every recipe your team added
   - Mention each teammate by their GitHub username (e.g. `@sara-dev`)
6. Click **Create pull request**

✅ The instructor can now see everything your team built.

---

---

# Instructions for Teammates

---

### Step 1 — Accept the GitHub invitation

The team lead sent you an invitation by email.

1. Open the email from GitHub (subject: "[team lead name] invited you to collaborate")
2. Click **Accept invitation**
3. You are now a collaborator on the team lead's fork

> ⚠️ **You must accept the invitation before doing anything else.**
> Without it, your push in Step 7 will be refused.

---

### Step 2 — Clone the team lead's fork to your computer

Cloning means downloading a copy of the project to your own computer so you can work on it.

Open your terminal and run:

```bash
git clone https://github.com/TEAM-LEAD-USERNAME/our-recipe-book.git
```

> **Example:** If the team lead's username is `sara-dev`, you run:
> ```bash
> git clone https://github.com/sara-dev/our-recipe-book.git
> ```

Then move into the project folder:

```bash
cd our-recipe-book
```

✅ You should now see the project files when you run `ls` (Mac/Linux) or `dir` (Windows).

---

### Step 3 — Create your own branch

A branch is your personal workspace inside the project. You make your changes there without touching anyone else's work.

**Never work directly on `main`.** Always create a branch first.

```bash
git checkout -b add-recipe-YOUR-RECIPE-NAME
```

Replace `YOUR-RECIPE-NAME` with the name of your recipe in lowercase, with hyphens instead of spaces.

> **Examples:**
> ```bash
> git checkout -b add-recipe-jollof-rice
> git checkout -b add-recipe-banana-bread
> git checkout -b add-recipe-pasta-carbonara
> ```

✅ Your terminal should show:
`Switched to a new branch 'add-recipe-jollof-rice'`

---

### Step 4 — Copy the recipe template

The template is the file `recipes/_template.md`. Copy it and give the copy your recipe's name.

```bash
cp recipes/_template.md recipes/YOUR-RECIPE-NAME.md
```

> **Example:** For jollof rice:
> ```bash
> cp recipes/_template.md recipes/jollof-rice.md
> ```

✅ You should now see `recipes/jollof-rice.md` in your folder.

---

### Step 5 — Fill in your recipe

Open your new file in any text editor (VS Code, Notepad, TextEdit — whatever you have).

You will see placeholder text. Replace every placeholder with your real content:

**Before (template):**
```markdown
# Recipe Name

> One sentence that makes someone want to cook this.

**Category:** Dessert / Main dish / Breakfast / Snack
**Prep time:** ?? min
**Cook time:** ?? min
**Serves:** ??

## Ingredients

- Ingredient with quantity (e.g. 2 cups of flour)
```

**After (your recipe):**
```markdown
# Jollof Rice

> A smoky, flavourful West African rice dish cooked in a rich tomato sauce.

**Category:** Main dish
**Prep time:** 20 min
**Cook time:** 45 min
**Serves:** 4

## Ingredients

- 2 cups long-grain parboiled rice
```

**Requirements — your recipe must have:**
- At least 4 ingredients, each with a quantity
- At least 4 steps, written so a stranger can follow them
- A tip at the end (a substitution, a trick, or a serving suggestion)

---

### Step 6 — Add your recipe to the list in README.md

Open `README.md`. Find this line near the top:

```
<!-- ADD YOUR RECIPE LINK HERE -->
```

Add your recipe on the line just above the comment, like this:

```markdown
- [Chocolate Chip Cookies](recipes/chocolate-chip-cookies.md)
- [Jollof Rice](recipes/jollof-rice.md)
<!-- ADD YOUR RECIPE LINK HERE -->
```

> **Important:** Use the exact filename you created in Step 4, inside `recipes/`.

---

### Step 7 — Stage and commit your changes

Committing means saving a snapshot of your work with a message describing what you did.

First, stage the two files you changed:

```bash
git add recipes/jollof-rice.md README.md
```

Then commit them:

```bash
git commit -m "Add recipe for jollof rice"
```

> **Commit message rules:**
> - Start with a capital verb: `Add`, `Fix`, `Update` — not `added` or `i added`
> - Say what you did in plain words
> - Keep it under 72 characters
>
> ✅ Good: `Add recipe for jollof rice`
> ❌ Bad: `my recipe`, `update`, `done`

✅ Your terminal should show something like:
`[add-recipe-jollof-rice abc1234] Add recipe for jollof rice`

---

### Step 8 — Push your branch to GitHub

Pushing uploads your branch to the team lead's fork on GitHub.

```bash
git push origin add-recipe-jollof-rice
```

> Replace `add-recipe-jollof-rice` with your actual branch name from Step 3.

✅ GitHub will show a message like:
`Branch 'add-recipe-jollof-rice' set up to track remote branch.`

---

### Step 9 — Open a pull request

A pull request (PR) is a formal request for the team lead to review and merge your work.

1. Go to the team lead's fork on GitHub
2. GitHub shows a yellow banner: **"Compare & pull request"** — click it
   - If you don't see the banner, click the **Pull requests** tab, then **New pull request**
3. Check the top of the page — it should say:
   `base: main ← compare: add-recipe-jollof-rice`
4. Fill in the form — the template is already there waiting for you:
   - **Title:** `Add recipe for jollof rice`
   - **Description:** fill in every section (What, Why, How to test, Screenshots, Checklist)
5. Under **Reviewers**, assign at least one teammate
6. Click **Create pull request**

> See [the example PR](.github/PULL_REQUEST_EXAMPLE.md) if you are not sure what to write.

✅ Your PR is now visible to the whole team under the **Pull requests** tab.

---

### Step 10 — Review a teammate's pull request

Every person must review at least one PR that is not their own. This is not optional.

1. Go to the **Pull requests** tab in the team lead's fork
2. Open a PR that is waiting for review (not yours)
3. Click **Files changed** to see what they added
4. Read the recipe carefully:
   - Do the ingredients have quantities?
   - Do the steps make sense in order?
   - Is anything unclear or missing?
5. Leave **at least one comment** — click the `+` icon on a line to leave an inline comment
   - Point out something to fix: *"Step 2 says 'mix it' — mix what exactly?"*
   - Or confirm something is good: *"The tip about chilling the dough is a great detail."*
6. Click **Review changes** (top right of Files changed)
7. Choose **Approve** if everything looks good, or **Request changes** if something needs fixing
8. Click **Submit review**

> ⚠️ Clicking Approve without leaving a comment is not accepted.

---

### Step 11 — Address review feedback on your own PR

If your reviewer requested changes, fix them and push again.

Make your fixes, then:

```bash
git add recipes/jollof-rice.md
git commit -m "Fix: add quantities to ingredients in jollof rice"
git push origin add-recipe-jollof-rice
```

The PR updates automatically — no need to open a new one.

Once you have **1 approval**, tell the team lead your PR is ready to merge.

---

## File Structure

```
our-recipe-book/
├── README.md                 ← you are here
├── recipes/
│   ├── _template.md          ← copy this, never edit it
│   └── chocolate-chip-cookies.md   ← example recipe
└── .github/
    ├── PULL_REQUEST_TEMPLATE.md    ← fills the PR form automatically
    └── PULL_REQUEST_EXAMPLE.md     ← read this before opening your PR
```

> **Do not modify `_template.md`** — it is shared by the whole class. Any PR that edits it will be rejected.
