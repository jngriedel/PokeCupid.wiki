# /log-in
The login page is a modal on the splash page. Posting to this route logs the user in.
 * POST /log-in
# /log-out
This route will log the user out and redirect to the login page
 * GET /log-out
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
* PUT /users/:userId/:property   Update the profile information


# /user
This page displays another user's profile, including their images and bio. 

* GET /users/:userId Display user information
* POST /user/:userId/images Add a new image

# /matches
This page displays all the matches a user has. From this page a user can message their messages
* GET /matches display matches page
* GET /matches/:userId Get all matches for user
* POST /matches/pass Mark a user as passed or not interested in

# /messages
* GET /messages/:matchId Get all messages for this match
* POST /messages post a new message
* PUT and DELETE /messages/:messageId edit or delete a message

# /images
* DELETE /images/:imageId Delete an image
* PATCH /images/:imageId Edit an image