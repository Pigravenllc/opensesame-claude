---
name: plan-meals
description: Plan a week of meals from the person's own Open Sesame recipes and cookbooks. Use when they ask for a meal plan, a week of dinners or what to cook.
---

# Plan meals

1. Ask only what you need: how many days and meals, diets or foods to avoid, time available. Use what they already said.
2. Call `list_my_cookbooks` and `search_my_recipes` (words such as an ingredient in `query`, or narrowed by `course`, `cuisine`, `tag` or `cookbookId`) to find candidates; it answers 10 a page, so ask for the next `page` until there are enough. Use `get_my_recipe` to check ingredients and timing for the ones you pick.
3. Propose a plan by day, favoring variety and shared ingredients. Name each dish and link every one to its recipe page.
4. If the box has too few matches, say so and offer public recipes from `search_public_recipes`, linked the same way.
5. On request, list the combined ingredients. Change the plan on request. Do not change the account unless they ask (for example `create_cookbook` and `add_recipe_to_cookbook` to keep the plan as a cookbook).
