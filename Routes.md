## Frontend Routes

* Index: /
* Profile Show: /profile/:profileId
  1. Collections Index: /profile/:profileId/collections
  2. Collection Show: /profile/:profileId/collections/:collectionId
  3. Collection Create: /profile/:profileId/collections
  4. Collection Delete: ' /profile/:profileId/collections/:collectionId
* Recipe Show: /recipes/recipeId

## Backend Routes
* Profile:
  1. 'GET' /api/profile/:profileId
  2. 'POST' /api/profile
  3. 'PATCH' /api/profile/:profileId/edit
  4. 'DELETE' /api/profile/:profileId
* Collections:
  1. 'GET' /api/profile/:profileId/collection
  2. 'GET' /api/profile/:profileId/collection/:collectionId
  3. 'POST' /api/profile/:profileId/collection/
  4. 'PATCH' /api/profile/:profileId/collection/:collectionId/edit
  5. 'DELETE' /api/profile/:profileId/collection/:collectionId
* Recipes:
  1. 'GET' /api/recipes/
  2. 'GET' /api/recipes/:recipeId
  


