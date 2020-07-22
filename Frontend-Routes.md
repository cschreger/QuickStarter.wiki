Component Organization:

•	Root
* * App
* * * Navigation Bar/Header
* * * Main content
* * * Footer

***


Following routes will render components into “Main Content”:

/
* Splash/Homepage

/login
* Login Page (Session form)

/signup
* Signup Page (Session form)

/learn
* Creating a project info Page

/start
* Create a project

/profile
* View profile page

/projects
* Projects index page

/projects/:project_id
* Individual project show page

/projects/:project_id/edit
* Edit an individual project

/projects/:project_id/backings
* View all backings for a project (broken down by reward)

/explore
* Visit categories/sub-categories/curated project lists

/explore/category/category_id
* View projects for a specific category

/explore/category/category_id/projects/:project_id
* Individual category-based project show page
