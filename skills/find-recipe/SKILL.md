---
name: find-recipe
description: Find a recipe on Open Sesame. Searches the person's own recipes first when signed in, otherwise public recipes. Use when they ask to find, look up or suggest a recipe.
---

# Find a recipe

1. Turn the request into search terms (dish, ingredient, diet, time).
2. Call `search_my_recipes` first only when the person asks for their own recipes or an account tool has already answered in this conversation: an account tool called while they are signed out starts a sign-in. Otherwise go to step 3.
3. Otherwise, or when their own recipes have no good match, call `search_public_recipes`. Use `explore` for open requests such as what is new.
4. Use `get_my_recipe` or `get_public_recipe` when the person wants details.
5. List the best few results with a one-line description each, and link every one to its recipe page. Say whether each is theirs or public. If nothing fits, say so and suggest changed terms.
