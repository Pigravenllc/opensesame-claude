# Open Sesame for Claude

Connects Claude to [Open Sesame](https://opensesame.pigraven.com), a recipe site. Claude can search and read public recipes and cookbooks without an account. After you sign in, it can also work with your own recipe box: find your recipes, save new ones from a link or pasted text, organize cookbooks and set what is public.

## Install

```
/plugin marketplace add Pigravenllc/opensesame-claude
/plugin install opensesame@opensesame
```

The connector is `https://opensesame.pigraven.com/api/mcp`. Sign-in starts only when Claude calls a tool that needs your account; searching public recipes never asks for it.

## Skills

- **save-recipe**: save a recipe from a page link, pasted text or the conversation. Claude shows the draft first and saves only after you agree.
- **plan-meals**: plan a week of meals from your own recipes and cookbooks.
- **find-recipe**: search your recipe box when signed in, otherwise public recipes.

Every answer links to the recipe's page on Open Sesame.

## Tools

Open: `search_public_recipes`, `get_public_recipe`, `get_public_cookbook`, `get_profile`, `explore`.

Read your account (`recipes:read`): `search_my_recipes`, `get_my_recipe`, `list_my_cookbooks`, `get_my_cookbook`, `list_saved_recipes`.

Change your account (`recipes:write`): `create_recipe`, `update_recipe`, `set_recipe_visibility`, `set_cookbook_visibility`, `create_cookbook`, `add_recipe_to_cookbook`, `remove_recipe_from_cookbook`, `save_recipe`, `unsave_recipe`, `like_recipe`, `unlike_recipe`, `follow`, `unfollow`, `import_recipe`. Nothing can be deleted through the connector.

## Support and privacy

Support: opensesame@pigraven.com. Privacy policy: <https://opensesame.pigraven.com/privacy>

## License

MIT, see `LICENSE`.
