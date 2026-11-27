# Example Pull Request — Use This as a Guide

> This is what a completed pull request looks like.
> When you open your own PR, fill in the template the same way.

---

**PR Title:** `Add recipe for chocolate chip cookies`

**Branch:** `add-recipe-chocolate-chip-cookies` → `main`

---

## What does this PR do?

Adds a new recipe page for chocolate chip cookies to the recipe book.
The file `recipes/chocolate-chip-cookies.md` is created from the template,
and a link to it is added in `README.md`.

## Why?

The recipe book had no dessert recipes yet. Chocolate chip cookies are a
classic that most people know, which makes it a good first example for the
project.

## How to review and test

- [x] Open `recipes/chocolate-chip-cookies.md` on GitHub and read through it
- [x] Check that every ingredient has a quantity
- [x] Check that the steps are in the right order and easy to follow
- [x] Leave at least one inline comment before approving

## Screenshots

> In your own PR, paste a screenshot of your `.md` file as it renders on GitHub.
> The reviewer should be able to see the full recipe without leaving the PR page.

## Checklist

- [x] I copied `_template.md` and did not edit it directly
- [x] I added my recipe link to `README.md`
- [x] My branch is named `add-recipe-chocolate-chip-cookies`
- [x] My commit message starts with a capital verb — `Add recipe for chocolate chip cookies`
- [x] I have not changed any other files

---

## What the changed files look like

### `recipes/chocolate-chip-cookies.md` — new file

```markdown
# Chocolate Chip Cookies

> Crispy on the outside, chewy on the inside.

**Category:** Dessert
**Prep time:** 15 min
**Cook time:** 12 min
**Serves:** 24 cookies

## Ingredients

- 2¼ cups all-purpose flour
- 1 tsp baking soda
- 1 tsp salt
- 1 cup butter, softened
...

## Instructions

1. Preheat oven to 375°F (190°C).
2. Mix flour, baking soda and salt. Set aside.
...
```

### `README.md` — one line added

```diff
 ## Recipes

 - [Chocolate Chip Cookies](recipes/chocolate-chip-cookies.md)
+- [Your Recipe Name](recipes/your-recipe-name.md)
  <!-- ADD YOUR RECIPE LINK HERE -->
```

---

## What a good review comment looks like

**Reviewer writes on step 3:**

> "Could you say how long to beat the butter and sugar?
> Something like '2–3 minutes until pale and fluffy' would help
> someone who has never baked before."

**Author replies:**

> "Good point — updated step 3 with the timing. Thanks!"

---

> **Remember:** a PR with an empty description, no screenshot, and no checklist
> is not a professional pull request. Take 5 minutes to fill it in properly.
