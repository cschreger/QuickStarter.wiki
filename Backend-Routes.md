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

* GET /api/projects – Fetch all projects
* GET /api/projects/:project_id – Fetch individual project show page
* POST /api/projects – Create new project (must be signed in)
* PATCH /api/projects/:project_id – Edit your project (must be signed in/project owner)
* DELETE /api/projects/:project_id – Delete your project (must be signed in/project owner)


Rewards:

* GET /api/projects/:project_id/rewards - Fetch all rewards for a project
* POST /api/projects/:project_id/rewards – Create a new reward for your project (must be signed in/project owner)




Backings:

* GET /api/backings – Fetch all backings
* POST /api/backings – Make a new backing for someone's project (must be signed in)


Categories:

* GET /api/categories – View all categories for projects
* GET /api/categories/:category_id – View all project for a given category

