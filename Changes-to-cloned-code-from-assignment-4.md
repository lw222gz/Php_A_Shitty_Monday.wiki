Here are changes that was made to the assignment 4 code:

- Made a SessionHandler script to make it easier for the session handling. Where there was $_SESSION["example"] = true; code there is now instead => $this -> sh -> setExampleSession(true);

- Removed the DateTimeView for it had no purpose in this application

- No longer useing the .bin for user storage, also move all of that to a db.

- Email verification for the registration of a new account.

- If a user just registered, instead of getting the login view they get a message informing about the email verification.