
## Use Case One
***NTS: Steps 3 - 5 have basically been combined since the register page is on the landing page. Will extract to it's own page at a later time, but like the current set up more at the moment.**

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