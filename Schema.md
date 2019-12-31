## Users

| columns       | datatype         | constraints  |
| ------------- |:-------------:| -----:|
| username     | string | null:false |
| password_digest     | string      |   null:false |
| session_token | string     |   null:false |
| session_token_idx | index | idx_users_on_session_token |
| username_idx | index | idx_users_on_username |

## Recipes
| columns       | datatype         | constraints  |
| ------------- |:-------------:| -----:|
| recipe_name     | string | null:false |
| recipe_type     | string      |   null:false |
| recipe_description | textarea | null:false |
| recipe_instructions | textarea | null:false |
| region_id | integer     |   null:false |
| ingredients_id | integer | null:false |

## Ingredients
| columns | datatype | constraints|
|---------|:---------:|----------:|
| ingredient_name| string | null:false|
| recipe_id | integer | null:false|


## Regions
| columns | datatype | constraints|
|---------|:---------:|----------:|
| region_name | string | null:false|
| recipe_id | integer | null:false|