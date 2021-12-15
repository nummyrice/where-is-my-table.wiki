# Users

### Sign Up Functionality
User Story
as a restaurant guest, I want to create an account (```/signup```) so I can make a table reservation

Acceptance Criteria
- [ ] A link/button appears in the navigation for Sign Up (only when not already logged in).
- [ ] When clicking the link/button the user is redirected to a sign-up form (/signup).
- [ ] After filling out the form and clicking a Submit button an account is created.
- [ ] The user is redirected to a list of times/tables for the current date that are still available to reserve
- [ ] The user can visually identify they’ve been logged in/signed up by having their username displayed at the top nav bar to the right

### Login Functionality
User Story
As a guest with an account I want to login (```/login```)to my account to select a table to reserve

Acceptance Criteria

- [ ] main page only renders splash unless the user is logged in
- [ ] a link button appears in the navigation bar which will drop down inputs for login credentials
- [ ] after filling out the form with username and password and clicking a Login button the user is logged in
- [ ] the user is redirected to main which will now displays their name on the top right of the nav bar
- [ ] The user is redirected to a list of all available time slots which are still available for the current date


### Logout Functionality
User Story
As a user with an account I want to logout (```/logout```)of my account to ensure it is not used without my permission

Acceptance Criteria

- [ ] when selecting your profile image, you will be brought to your profile page(```/profile```). A logout link button will be displayed
- [ ] after clicking the Logout button, the user will be signed out of the session and redirected to the splash page.


### Company Account
User Story
As a restaurant employee I want to login (```/login```) to view current reservations and waitlist for the business

Acceptance Criteria

- [ ] when on the login page there will be a special button labeled "demo restaurant" which allows one access to the primary functionality of this web app
- [ ] no other users than the one "demo restaurant" user can gain access to the following functionality

# Reservations

### Create a Reservation
User Story
As a restaurant employee I want to book a guest's reservation (```/reservations```) to add them to our schedule

Acceptance Criteria
- [ ] on the left side bar the "booked" drop down has a plus on its right side that can be clicked
- [ ] when activated, a modal will display over the screen
- [ ] the modal contains scroll wheels for the date, time, and tables still available
- [ ] to the far right in the Reservation modal the user can type a phone number, name or email. This will begin searching the database for matches
- [ ] if a match is found, the profile can be selected and it will be added to the reservation
- [ ] the user can then select, add any tags to the reservation such as "wheelchair", "wheat allergy", etc.
- [ ] if a user is not found, they can be created on the spot with the "New Guest" button (see create new guest section)

### View Reservation Schedule
User Story
As a restaurant employee I want to view reservations for today (```/reservations```) to ensure I am prepared for arriving guests

Acceptance Criteria
- [ ] on the main screen there is a date listed at the top of the screen
- [ ] click the date to display a calendar that allows one to jump to a different date
- [ ] left and right buttons on either side of this date can be selected to move forward and backward through the calendar dates
- [ ] below the date is a chronological, horizontal scrolling list of times in 15 minute intervals
- [ ] the user can scroll left and right through the current date and a green line indicates the current time to the minute
- [ ] blocks are displayed in each 15 minute interval that represent the time slots
- [ ] each time slot contains the number of guests the table can hold and the section of the restaurant the reservation represents
- [ ] time slots that are already designated as a reservation will appear in a solid color
- [ ] these blocks will display the party size, preferred section and can be clicked for details
- [ ] when clicked to display details a modal while appear over the screen
- [ ] the display modal will show any associated tags, the status of the table as well as the user information

### Edit Reservation Schedule
User Story
As a restaurant employee I want to edit a reservation (```/reservations```) to correct details if changes need to be made for the guest

Acceptance Criteria
- [ ] when selecting the reservation from the schedule block list, the display modal will have the option to "EDIT" reservation
- [ ] when edit is selected, the user is brought to the add reservation screen to make a new selection for this guest.
- [ ] from here the guest can also be changed for the current reservation.

### Delete reservation
User Story
As a restaurant employee I want to cancel a reservation (```/reservations```) in case there was a last minute cancellation

Acceptance Criteria
- [ ] when viewing the reservation details from the reservation schedule, there will be an option to "CANCEL RESERVATION" as well as "EDIT"
- [ ] when selected, a second modal will appear confirming that the user wants to cancel the reservation. This will open the timeslot up again for other guests to book

### Reservation List-View
User Story
As a restaurant employee I want to view a sorted list of booked reservations (```/reservations```) to more easily find the reservation I'm looking for

Acceptance Criteria
- [ ] the left-most column is the main screen sidebar which allows the user to locate information in a different way
- [ ] click the arrow next to the booked row
- [ ] this will display a dropdown with similar information to the Reservation Schedule
- [ ] each listing can be selected to bring up the same details modal 
- [ ] this list can be filtered alphabetically, chronologically, etc.

# Guests

### Create Guests
User Story
As a restaurant employee I want to add new guests into our database (```/users```) to then create a reservation for them

Acceptance Criteria
- [ ] guests can be created by themselves using the link on the restaurant website, but for this project the focus will be on making them when creating a reservation
- [ ] when creating a new reservation, the right-most column allows guest-lookup by name, email and phone number
- [ ] however the option for "NEW GUEST" is also available
- [ ] when selected a form with fields for first name, last name, phone, email, etc is displayed
- [ ] error handling must detect duplicate first and last name combos as well as unique phone numbers and email addresses
- [ ] when the reservation is finally submitted, the user is created and then the reservation is created to link to that guest

### Edit Guest
User Story
As a restaurant employee I want edit a guests information for them (```/users```) to maintain accuracy and keep contact info up to date.

Acceptance Criteria
- [ ] When a user is added to a reservation the "DETAILS" option is available above.
- [ ] When selected the details for that user are displayed. Each field can be edited
- [ ] upon submission of the form, the user's info is updated and the reservation is linked to the updated guest

### Delete Guest
User Story
As a user I want to delete my account because I do not want to book tables with this restaurant anymore.

Acceptance Criteria
- [ ] guest deletion cannot be done by employees, but only by users themselves when logged in. For this project, the only option when logged in will be to delete account.
- [ ] when this option is selected, a confirmation modal will appear. If the user confirms they would like to delete their account then they will be redirected to the splash page where they can signup again if they'd like
- [ ] please note that this is in preparation for a more robust experience for users to reserve tables themselves through the restaurant website. These features will be added in a future update.

### Search Guests
User Story
As a restaurant employee I want to be able to look up guests if they already have an account (```/users```) so that I can easily add them to the reservation

Acceptance Criteria
- [ ] as mentioned before, when selecting a new reservation you must attach a guest
- [ ] the first step is to search for their phone number, name, or email to determine if they already exist as a user.
- [ ] the search bar to the right on the reservation modal will allow an employee to search through the users table and attempt to locate the guests account

# Waitlist

### Add Waiting Guest
User Story
As a restaurant employee I want to add a new guest to the waiting list (```/waitlist```) so that we can keep tabs on who needs to be sat next

Acceptance Criteria
- [ ] on the left main page sidebar is a row for waitlist. At the end of the row is a plus button which will bring up the modal for adding guests to the waitlist
- [ ] this modal contains a column for today's date, guest count, and the quoted wait time.
- [ ] just as with the Add Reservation Modal, the right most portion of the modal is reserved for looking-up/creating a guest for the waitlist
- [ ] when this modal is submitted, the guest will be added to the waiting list drop down under waitlist on the sidebar
- [ ] most importantly, the timer will start to click down from the quoted time
- [ ] after the timer hits zero it will turn red and start counting into "negative" time

### Edit Waiting Guest
User Story
As a restaurant employee I want to edit a waitlisted guest (```/waitlist```) so that the party size is properly reflected.

Acceptance Criteria
- [ ] on the left main sidebar, when the waitlist is selected, the drop down of all waitlisted guests will be displayed in chronological order
- [ ] when selected, the "Add to Waitlist" modal will appear allowing you to adjust any details and return them to the waitlist
- [ ] Each waitlist entry has a default status of waiting
- [ ] by clicking the symbol on the left side of the entry, the status can be adjusted from "waiting" to "partially sat", and "sat"

### Delete waiting Guest
User Story
As a restaurant employee i want to delete a guest from the waitlist (```/waitlist) in case they no longer need a table.

Acceptance Criteria
- [ ] on the right of each waitlist entry there is a trashcan icon. When selected a confirmation modal will appear which then deletes the entry from the waitlist upon confirmation

