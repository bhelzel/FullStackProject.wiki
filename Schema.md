## Profiles Table
| columns       | datatype         | constraints  |
| ------------- |:-------------:| -----:|
| id | integer | null:false, primary_key |
| username     | string | null:false, indexed, unique |
|email | string| null:false|
| password_digest     | string      |   null:false |
| session_token | string     |   null:false, indexed, unique |
   * has_many: `collections`, `foreign_key`: `collection_id`

## Recipes Table
| columns       | datatype         | constraints  |
| ------------- |:-------------:| -----:|
| id | integer | null:false, primary_key |
| recipe_name     | string | null:false |
| recipe_type     | string      |   null:false |
| recipe_region | string | null:false |
| recipe_directions | string | null:false |
| recipe_ingredients | textarea | null:false |
| collection_id | integer   |   foreign_key, null:false |
| ingredients_id | integer | null:false |
   * has_many: `collections`, `foreign_key`: `collection_id`
   * has_many: `ingredients`

## Ingredients Table
| columns | datatype | constraints|
|---------|:---------:|----------:|
| ingredient_name| string | null:false|
| recipe_id | integer | null:false, foreign_key|
   * has_many: `recipes`, `foreign_key`: `recipe_id`

## Collections Table
| columns | datatype | constraints|
|---------|:---------:|----------:|
| id | integer | null:false |
| collection_name | string | null:false|
| collection_id | integer |null:false, foreign_key|
| recipe_id | integer | null:false|
   * has_many: `recipes`, `foreign_key`: `recipe_id`
   * belongs to: `profile`

