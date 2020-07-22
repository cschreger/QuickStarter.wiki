Sample State

{
	entities: {
		
		users: {
			1: {
				id:1,
				name: “Cade Schreger”
				email: cschreger@gmail.com
				location: New York, NY
			}

			2: {
				id:2,
				name: “Rosemary Gonzaga”
				email: rgonzaga@aaonline.com
				location: New York, NY
			}
         }

                projects: {

			1: {
				id: 1,
				title: “First Kickstarter Project!”
                                description: “This is my first Kickstarter project. I’m just getting used to things.”
                                goal_funding: 3,000
                                current_funding: 510
                                creator_id: 1
                                category_id: 1
                                Location: New York, NY
			}

			2: {
				id: 2,
				title: “New a/A Campus
                                description: “Help app Academy achieve their dream of opening up a full campus in the booming tech mecca of 
                                Denver, Colorado.”
                                goal_funding: 1,500,000
                                current_funding: 241,100
                                creator_id: 2
                                category_id: 2
                                Location: Denver, CO
			}
		}

                rewards: {

			1: {
				id: 1,
				project_id: 2
				title: “Free Bootcamp!”
                                description: “For a generous donation of $10,000, we’ll give you access to our complete Software Engineering 
                                curriculum online.”
                                pledge_amt: 10,000
                                delivery_date: Immediately (don’t know how this would work in “date format”)
                                ship_to: N/A
			}
		}

		
		backings:
			1: {
				backer_id: 1,
                                project_id: 2,
                                reward_id: 1
			}

                        2: {
				backer_id: 2,
                                project_id: 2,
                                reward_id: 1
			}
		}

		categories:

			1: {
				category: “Passion Projects”
			}
			2: {
				Category: “Technology”
			}
		}

