# Our Recipe Book

A collection of favourite recipes built by the class — one pull request at a time.

## Recipes

- [Chocolate Chip Cookies](recipes/chocolate-chip-cookies.md)
<!-- ADD YOUR RECIPE LINK HERE -->

---

> Before opening your PR, read the [example pull request](.github/PULL_REQUEST_EXAMPLE.md) to see exactly what a completed one looks like.

---

## Workflow Overview

```
Instructor repo (upstream)
        │
        │  Team lead forks once
        ▼
Team lead's fork  ◄─── each member opens a PR here
        │
        │  Team lead merges all recipes
        │
        │  Team lead opens one final PR
        ▼
Instructor repo (upstream)
```

---

## Instructions for the Team Lead

You do this once at the start, and once at the end.

### At the start

**1. Fork the instructor's repository**

Go to the instructor's repository URL and click **Fork**.
This creates your team's copy under your own GitHub account.

**2. Invite your teammates as collaborators**

In your fork on GitHub: **Settings → Collaborators → Add people**  
Add every teammate by their GitHub username.  
They will receive an email invitation — they must accept it before they can push.

**3. Share your fork URL with the team**

Give everyone the URL of your fork. It looks like:
`https://github.com/YOUR-USERNAME/our-recipe-book`

### At the end

Once all teammates have merged their recipes into your fork:

**4. Open a pull request to the instructor's repo**

Go to your fork on GitHub. Click **Contribute → Open pull request**.  
This sends all your team's recipes to the instructor in one PR.

Fill in the PR description:
- List every recipe your team added
- Mention each teammate by GitHub username

---

## Instructions for Teammates

### 1. Accept the collaborator invitation

Check your email for an invitation from GitHub and accept it.
You will not be able to push without accepting first.

### 2. Clone the team lead's fork

```bash
git clone https://github.com/TEAM-LEAD-USERNAME/our-recipe-book.git
cd our-recipe-book
```

### 3. Create your branch

```bash
git checkout -b add-recipe-jollof-rice
```

Name it `add-recipe-` followed by your recipe name in lowercase with hyphens.  
Good: `add-recipe-jollof-rice` `add-recipe-banana-bread`  
Bad: `my-branch` `update` `recipe`

### 4. Create your recipe file

Copy the template:

```bash
cp recipes/_template.md recipes/jollof-rice.md
```

Open your new file and replace every placeholder:

| Placeholder | Replace with |
|---|---|
| `Recipe Name` | Your recipe's name |
| `One sentence...` | A short, appetising description |
| `CATEGORY` | Main dish, Dessert, Breakfast, or Snack |
| `?? min` | Your actual prep and cook times |
| `Serves ??` | How many people it feeds |
| Ingredient list | Your real ingredients with quantities |
| Instruction steps | Clear numbered steps anyone can follow |
| Tip | A substitution, trick, or serving suggestion |

**Minimum:** 4 ingredients and 4 steps. Write in your own words.

### 5. Add your recipe to the list in README.md

Find the line `ADD YOUR RECIPE LINK HERE` and add:

```markdown
- [Jollof Rice](recipes/jollof-rice.md)
```

### 6. Commit your work

```bash
git add recipes/jollof-rice.md README.md
git commit -m "Add recipe for jollof rice"
```

Commit message rules: start with a capital verb (`Add`, `Fix`, `Update`), say what you added, keep it under 72 characters.

### 7. Push your branch

```bash
git push origin add-recipe-jollof-rice
```

### 8. Open a pull request to the team lead's fork

Go to the team lead's fork on GitHub.  
Click **Compare & pull request** — make sure the base is the team lead's `main`, not the instructor's repo.

Fill in the PR form using the template. See the [example](.github/PULL_REQUEST_EXAMPLE.md) if you are unsure.

### 9. Review a teammate's PR

You must review at least one PR that is not your own.

1. Go to the **Pull requests** tab in the team lead's fork
2. Open a PR waiting for review
3. Click **Files changed** and read the recipe
4. Leave at least one comment — a question, a correction, or specific feedback
5. Click **Review changes** → **Approve** or **Request changes**

Do not click Approve without reading. Write something specific.

### 10. Address feedback

If your reviewer requests changes, fix them on the same branch and push again:

```bash
git add .
git commit -m "Fix: clarify step 3 in jollof rice recipe"
git push origin add-recipe-jollof-rice
```

The PR updates automatically. The team lead merges once you have 1 approval.

---

## Rules

- Do not modify `_template.md` — it is shared by everyone
- One recipe per person, one PR per recipe
- All content must be your own words
- Teammates push to the team lead's fork — not to the instructor's repo directly
