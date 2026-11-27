# Our Recipe Book

A collection of favourite recipes built by the class — one pull request at a time.

## Recipes

- [Chocolate Chip Cookies](recipes/chocolate-chip-cookies.md)
<!-- ADD YOUR RECIPE LINK HERE -->

---

## How to Contribute

> Before opening your PR, read the [example pull request](.github/PULL_REQUEST_EXAMPLE.md) to see exactly what a completed one looks like.

### 1. Fork this repository

Go to the repository URL your instructor shared and click **Fork** (top right).  
Only **one person per team** forks. Everyone else clones from that fork.

### 2. Clone the fork to your computer

```bash
git clone https://github.com/YOUR-TEAM-ACCOUNT/our-recipe-book.git
cd our-recipe-book
```

### 3. Connect to the original repo

```bash
git remote add upstream https://github.com/INSTRUCTOR-USERNAME/our-recipe-book.git
```

### 4. Create a branch for your recipe

```bash
git checkout -b add-recipe-jollof-rice
```

Name it `add-recipe-` followed by your recipe name in lowercase with hyphens.  
Good: `add-recipe-jollof-rice` `add-recipe-banana-bread`  
Bad: `my-branch` `update` `recipe`

### 5. Create your recipe file

Copy the template:

```bash
cp recipes/_template.md recipes/jollof-rice.md
```

Open your new file and replace every placeholder with your real content:
- Recipe name, description, category, times, serving size
- Your ingredients with quantities
- Clear numbered steps anyone can follow
- A short tip at the end

**Minimum:** 4 ingredients and 4 steps. Write in your own words.

### 6. Add your recipe to the list in README.md

Find the line `ADD YOUR RECIPE LINK HERE` and add:

```markdown
- [Jollof Rice](recipes/jollof-rice.md)
```

### 7. Commit your work

```bash
git add recipes/jollof-rice.md README.md
git commit -m "Add recipe for jollof rice"
```

Commit message rules: start with a capital verb (`Add`, `Fix`, `Update`), say what you added, keep it under 72 characters.

### 8. Push and open a Pull Request

```bash
git push origin add-recipe-jollof-rice
```

On GitHub click **Compare & pull request** and fill in:

| Field | What to write |
|---|---|
| **Title** | `Add recipe for jollof rice` |
| **Description** | What the recipe is, where it comes from, and a screenshot of the file on GitHub |
| **Reviewers** | Assign at least one teammate |

### 9. Review a teammate's PR

You must review at least one PR that is not your own.

1. Go to the **Pull requests** tab in your team's fork
2. Open a PR waiting for review
3. Click **Files changed** and read their recipe
4. Leave at least one comment — a question, a suggestion, or feedback on a specific step
5. Click **Review changes** → **Approve** or **Request changes**

Do not click Approve without reading. Write something specific.

### 10. Address feedback and merge

If your reviewer requests changes, fix them on the same branch and push again — the PR updates automatically. With **1 approval**, click **Merge pull request**.

---

## Rules

- Do not modify `_template.md` — it is shared by everyone
- One recipe per person, one PR per recipe
- All content must be your own words
