
Here you will find the ongoing (and completed use cases) for the project. I thought about how to do this for awhile, do I layout the user interface first and then wire up all the back end piece by piece? Do I start with the database and move up? What ended up feeling more comfortable was more of a weaving technique. I'll come up with use cases and build from front to back and weave back up to the next use case (next webpage with new functionality) and in a sense create each part individually. So all use cases will go here and completed ones will get some sort of visual indication of completion.

## Use Case One
	1. User visits page
	2. System displays landing page
	3. User clicks create account
	4. System displays registration page
	5. User enters a username and password (and confirm password field)
	6. System checks availability of username
		a. Returns error if taken
		b. Returns error if passwords do not match or is too short
	7. System displays welcome page
		a. Has description of the things you can do
	8. User clicks next
	9. System displays watch list page
		a. Page has some type of message along the lines of (Watchlist empty, add something)

## Use Case Two
	1. User visits page
	2. System displays landing page
	3. User clicks login
	4. System displays login page
	5. User enters credentials
	6. System validates credentials
		a. Shows errors if creds are invalid
    7. System displays home page