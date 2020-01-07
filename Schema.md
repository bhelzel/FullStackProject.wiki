## Profiles Table
| columns       | datatype         | constraints  |
| ------------- |:-------------:| -----:|
| id | integer | null:false, primary_key |
| username     | string | null:false, indexed, unique |
| email | string| null:false|
| password_digest     | string      |   null:false |
| session_token | string     |   null:false, indexed, unique |
   * index on `username, unique: true`
   * index on `session_token, unique: true`
   * index on `email, unique: true`

## Recipes Table
| columns       | datatype         | constraints  |
| ------------- |:-------------:| -----:|
| id | integer | null:false, primary_key |
| name     | string | null:false |
| ingredients | textarea | null:false |
| directions | textarea | null:false |
| type     | string      |   null:false |
| region | string | null:false |
| vegan | boolean | null:false |
| vegetarian | boolean | null: false |
| pescetarian | boolean | null: false |
| wine_pairing | string |  |
| collection_id | integer   |   foreign_key, null:false |
   * has_many: `collections`, `foreign_key`: `collection_id`

## Collections Table
| columns | datatype | constraints|
|---------|:---------:|----------:|
| id | integer | null:false |
| collection_name | string | null:false|
| collection_id | integer |null:false, foreign_key|
| recipe_id | integer | null:false|
   * has_many: `recipes`, `foreign_key`: `recipe_id`
   * belongs to: `profile`

