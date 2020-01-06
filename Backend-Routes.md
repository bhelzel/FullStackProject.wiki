## Backend Routes
* Profile:
  1. 'GET' /api/profile/:profile_id (Profile page)
  2. 'POST' /api/profile (Create profile)
  3. 'PATCH' /api/profile/:profile_id/edit (Edit profile info)
  4. 'DELETE' /api/profile/:profile_id (Delete profile)
* Collections:
  1. 'GET' /api/profile/:profile_id/collections (Get user collections)
  2. 'GET' /api/profile/:profile_id/collections/:collection_id (Get collection)
  3. 'POST' /api/profile/:profile_id/collections/ (Create collection)
  4. 'PATCH' /api/profile/:profile_id/collections/:collection_id/edit (Edit collection)
  5. 'DELETE' /api/profile/:profile_id/collections/:collection_id (Delete collection)
* Recipes:
  1. 'GET' /api/recipes/ (Get all recipes)
  2. 'GET' /api/recipes/:recipe_id (Get a single recipe)