# Navigation Bar (header):
- Having first navigating to this page as an unlogged in user, the navbar will contain an icon, a log in button, and a sign up button.
- Being a logged in user, I should see a link to sign out, a profile icon with a dropdown menu of links (settings, add a friend, and transaction history), and an app logo icon.
# Home Page:
- Having first navigating to the site, A unlogged in user will see an explanation of the site with gifs and animations.
- Follows a color scheme that stays consistent throughout the site.
# Log In:
- Only available to an unlogged in user.
- Dispatches a modal to log in by email and password or with external 3rd party authentication.
# Sign Up:
- Only available to an unlogged in user.
- Will be its own page with a sign up form.
- Will be able to sign up with 3rd party authentication.
- User will be added to database if all form values pass their respective validations.
# Dashboard:
- Only available to a logged in user.
- Will contain three main sections
> ## Left side:
> will contain a list of friends.
> will contain a form to search for new friends by email or name
> ## Center Dashboard:
> This will contain a list of your transactions and a feed of settled tabs by your friends.
> Will contain open tabs waiting to be settled.
# Bills:
- Only available to a logged in user.
- Will contain a form where a user can add a bill and send a portion of that bill as an invoice to another user in their friends list.