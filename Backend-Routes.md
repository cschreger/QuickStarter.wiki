**HTML:**

* GET /  StaticPagesController#root



**API Endpoints:**

Users:

* GET /api/users/:user_id – User profile page (show page)
* POST /api/users – Sign Up 


Session:

* POST /api/session – Sign In
* DELETE /api/session – Sign Out


Projects:

* GET /api/projects – View all projects
* GET /api/projects/:project_id – Individual project show page
* POST /api/projects – Create new project (must be signed in)
* PATCH /api/projects/:project_id – Edit your project (must be signed in)
* DELETE /api/projects/:project_id – Delete your project (must be signed in)


Rewards:

* POST /api/projects/:project_id/rewards – Make a new reward for your project (must be signed in)
* PATCH /api/projects/:project_id/rewards/:reward_id – Edit a reward for your project (must be signed in)
* DELETE /api/projects/:project_id/rewards/:reward_id – Delete a reward for your project (must be signed in)



Backings:

* GET /api/projects/:project_id/backings – View all backings for your project (must be signed in)
* GET /api/projects/:project_id/rewards/reward_id/backings – View all backings for  a given reward for your project (must be signed in)


Categories:

* GET /api/categories – View all categories for projects
* GET /api/categories/:category_id – View all project for a given category


Search?
