---
name: save-recipe
description: Save a recipe to the person's Open Sesame account from a page link, pasted text or the conversation. Use when they ask to save, import or add a recipe.
---

# Save a recipe

1. Get the source: a link, pasted text, or the recipe worked out in this conversation.
2. Call `import_recipe` with the link or text. It returns a draft and saves nothing. If it is refused for a limit, say so with the page the answer names and stop: `create_recipe` would be refused too. If it fails otherwise, say why and offer to build the draft from what the person gave you.
3. Show the draft: title, ingredients, steps, and anything the import left out or guessed.
4. Ask whether to save it, and whether to put it in a cookbook (`list_my_cookbooks` shows the choices). Apply any edits they ask for.
5. Only after the person agrees, call `create_recipe` with the approved draft. Keep it private unless they ask for it to be public (`set_recipe_visibility`). If a cookbook was chosen, call `add_recipe_to_cookbook`.
6. Reply with the link to the saved recipe's page.

Never call `create_recipe` without that agreement. If the account tools ask the person to sign in, tell them why and wait.
