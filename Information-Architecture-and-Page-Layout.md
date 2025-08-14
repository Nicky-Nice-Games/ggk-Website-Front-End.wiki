# Navigation
The website's Navigation Menu is split into 3 sections on the left, center and right sides. The left side simply contains the Gizmo logo, which links to the Home page upon clicking. The right side will have a button that links to the login page if the user is not logged in. If they are logged in, however, this element is replaced by a dropdown button that displays the username and profile picture of the user. The dropdown has 2 options, one for viewing the player info page, and the other for logging out, which returns the user to the login page. 
The center has all the primary navigation buttons to access all the pages. The 4 main buttons displayed are About (which links to Process), Content (which links to Characters), News & Updates, and the Leaderboard. These are condensed into a single dropdown called "Pages" on mobile devices to be space-efficient. About and Content are also dropdowns, which have their constituent pages as dropdown children. About has Process and About Us, and Content has (Our) Mascot, Characters, Items and Tracks.
# Home
Three important goals for the home page were that it should provide a good first impression to the user (be visually appealing), give the user a sense of what the game is about and it's vibe, and allow them to easily navigate to and explore other pages on the website.

We achieved the first point, by including a bunch of fun graphics and breaking up the text into clear distinct sections.  The sections, are made clear through having their own distinct backgrounds and have scrolling image carousels separating them.  These graphics not only improve readability but also make the page visually interesting.

# About Us
The About Us page uses a simple setup which loads team data from a CSV and displays it in a tab layout. The AboutUsPage file fetches the CSV file data, then sorts each row into arrays for different teams, and passes them into a teamData (Component) map. This map is sent to TeamTabs (Component), which creates a tab for each team and shows the matching TeamTab (Component) panel when selected. Each TeamTab displays a title and a grid of Person cards with names, roles, emails, and images. Tailwind styling, background images, and gradients give the page a consistent and polished look, with GSP shown by default.
# Process
One of the greatest challenges when creating the process page was figuring out how to handle a text heavy page with out forcing the user to do a lot of scrolling.  To achieve this we used carousels and tabs for some of our sections, and in mobile we turned the sections into an accordion layout similar to how a lot of wikis handle their content.

# Content
## Mascot
The layout of the Mascot page is simple, with the left side having a small paragraph about Gizmo, and the right side having an image of Gizmo's ghost form. The image is above the paragraph on mobile devices.
## Characters
The Characters page layout has a single carousel that contains an image of each of the 6 playable characters in the game. Clicking on one of the characters will open a dialog box that gives a brief description on the character. 
## Items
The Items page layout includes the 4 different item types displayed in a row. Clicking on an item expands the item into a card that displays the different levels of the item as well as a description of what the item does.
## Tracks
The Tracks page features a select screen which displays the tracks in a horizontal row, and the user can click a track to display a dialog with an overview of the track.
# Leaderboard 
The Leaderboard page is comprised of two major layouts. The first is a track selection screen that uses the same component as the Tracks subpage of Content, and looks the same as a result. However, instead of opening a dialog popup, clicking a track displays the leaderboard data for that track using the second layout. This is a large data table with a translucent white background behind a backdrop image of the track the user selected, making it clear which track the user is looking at the leaderboard for without having to read the title, which also reflects the chosen track. The data table itself is large and has easily readable text, including the racer's placing, profile picture, username, race time and score.
# News and Updates
The News and Updates page has a layout is separated into 2 sections, the update cards and the information that is displayed within them. The update cards are displayed in a row of up to 3 cards and the most recent update being displayed near the top of the page. There is a previous and next button on the bottom of the page that allows the user to sift through the various updates. The most recent update is independent from this pagination and is displayed on every page. Its card is much bigger than the rest in order to emphasize its separation from the pagination. Once a card is clicked, the card is expanded and displays the content of the update.
# Player Info
## Stats
## Achievements
# Login
The Authentication page is built around a main AuthPage component that displays the game’s logo, title, and whichever form is currently active. It uses CurrentAuthForm to switch between the login form, signup form, and password reset page without leaving the screen. Each form, LoginForm, SignupForm, and PasswordResetPage, is styled using shadcn/ui components along with Tailwind CSS for consistent design. Login and signup actions use helper functions to communicate with the backend, save account details to local storage, and handle errors by showing messages and highlighting fields. A background image, gradient overlay, and clear form layouts give the page a polished and unified look.