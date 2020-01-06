## Backend Routes
* Profile:
  1. 'GET' /api/profile/:profileId (Profile page)
  2. 'POST' /api/profile (Create profile)
  3. 'PATCH' /api/profile/:profileId/edit (Edit profile info)
  4. 'DELETE' /api/profile/:profileId (Delete profile)
* Collections:
  1. 'GET' /api/profile/:profileId/collections (Get user collections)
  2. 'GET' /api/profile/:profileId/collections/:collectionId (Get collection)
  3. 'POST' /api/profile/:profileId/collections/ (Create collection)
  4. 'PATCH' /api/profile/:profileId/collections/:collectionId/edit (Edit collection)
  5. 'DELETE' /api/profile/:profileId/collections/:collectionId (Delete collection)
* Recipes:
  1. 'GET' /api/recipes/ (Get all recipes)
  2. 'GET' /api/recipes/:recipeId (Get a single recipe)