# /log-in
This page displays the log-in form with email and password, as well as the demo user log-in and sign-up options. The log-in route will also include the pokemon questionnaire
 * GET /log-in
 * POST /log-in
# /log-out
This route will log the user out and redirect to the login page
 * POST /log-out
# /sign-up
This page displays the sign-up form with email, password and confirmed password.
 * GET /sign-up
 * POST /sign-up
# /
This page is the home/landing page that displays the intro text and the sign-up and login buttons
 * GET /

# /discover
This page displays potential matches to the user and allows them to sort the profiles based on various criteria.
* GET /discover

# /profile
This page displays the user profile. One can also edit their personal info and questionnaire answers
* GET /profile
* PUT /profile   Update the profile information

* GET /profile/questions View all answers for the profile
* PUT /profile/questions Update question answers

# /user
This page displays another user's profile, including their images and bio. A user can like them or message them. 

* GET /user/:userId
* POST /user/:userId/message

# /matches
This page displays all the matches a user has
* GET /matches
