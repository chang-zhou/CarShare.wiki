Go to Https://carsharewebsite.herokuapp.com

1.A user related to another user.
	* 1.1 Click 'Log in' button on top of the home page to go to Login page
* 1.2 Login as bob using username/password : bob/bob
* 1.3 After logging in, on the profile page, click the 'My History' button on top to go to history page
* 1.4 Rental histories will be listed on the history page. The history record contains car owner information. Thus the renter is related to the car owner.
2.A user searches for list of domain objects that match a criteria.
	* 2.1 On the home page, enter a city name ('Seattle') or zipcode ('98104'), and click the 'Search' button.
* 	2.2 A list of car rental posts within the given city or zipcode will be shown.
3.A user views details of a particular domain object listed in the search results.
	* 3.1 Follow 2.2, clicking any post in the list will show details about that post, including the year, model, make, price, address of the car.
* 	3.2 The user can reserve the car, if it is still available, by clicking the 'Reserve' button. 
4.A user views all domain objects related to the user.
	* 4.1 Click 'Log in' button on top of the home page to go to Login page
* 	4.2 Login as bob using username/password : bob/bob
* 	4.3 On the profile page, click the 'My cars' button to view all cars owned by bob.
5.A user views all other users related to the user.
	* 5.1 Click 'Log in' button on top of the home page to go to Login page
* 	5.2 Login as bob using username/password : bob/bob
* 	5.3 After logging in, on the profile page, click the 'My History' button on top to go to history page
* 	5.4 Rental histories will be listed on the history page. The history record contains car owner information. So bob can view all other car owners related to him.
6.A user related to a domain object.
	* 6.1 Click 'Log in' button on top of the home page to go to Login page
* 	6.2 Login as bob using username/password : bob/bob
* 	6.3 After logging in, on the profile page, click the 'My Post' button on top to go to post-list page
* 	6.4 On post-list page, bob can create a new post by clicking the '+' button.
* 	6.5 When creating a new post, first select a car (if no car has been registered, register a car first), then put required information such as start date, end date, car info, price, address, etc.
7.A domain object related to another domain object.
	* 7.1 A post is related to a car. When creating new posts, the user must select a car first.
* 	7.2 A history is related to a user. 
8.An admin creates a user
	* 8.1 Log in as admin using admin/admin
* 	8.2 Go to home page, and click 'admin' button on top to go to admin page
* 	8.3 On admin page, create a new user by filling the form and clicking the 'create' button.
9.An admin lists all users
	* 9.1 Log in as admin using admin/admin
* 	9.2 Go to home page and click 'admin' button on top to go to admin page
* 	9.3 On admin page, all users will be listed on the left panel
10.An admin edits/updates a particular user
	* 10.1 Log in as admin using admin/admin
* 	10.2 Go to home page and click 'admin' button on top to go to admin page
* 	10.3 On admin page, all users will be listed on the left panel
* 	10.4 Click a user in the list, modify the information on the right panel, and click the 'update' button.
11.An admin removes a user
	* 11.1 Log in as admin using admin/admin
* 	11.2 Go to home page and click 'admin' button on top to go to admin page
* 	11.3 On admin page, all users will be listed on the left panel
* 	11.4 Click the 'x' button in the list to remove a user