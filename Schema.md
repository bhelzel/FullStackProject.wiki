## Users

| rows       | datatype         | constraints  |
| ------------- |:-------------:| -----:|
| username     | string | null:false |
| password_digest     | string      |   null:false |
| session_token | string     |   null:false |
| session_token_idx | index | idx_users_on_session_token |
| username_idx | index | idx_users_on_username |

## Recipes
## Regions