## longbox.js

As soon as a user logs in or reloads the page there is an OAuthStateChange event watcher that then grabs the user id and call the getCardsFromFirestore and getFoldersFromFirestore function which essentially iterates over all their cards/folders and repopulates to emulate persistence. I do believe there is a better way to do this but I have not been able get the firebase.persistence working yet.

### Field Sorting in Card List Section
There exists the sortDisplayedCards function that grabs the users input from the html whenever they press ascend or descend and then it passes the param to the function and carries out the correct order using orderBy function and populating the Card List section.

### Displaying Images When Hovering
We have the displayImage popup and the getImageURLFromStorage which work together so that whenever the user hovers overs the card name in Card List the document event listener which listens for mouse hovering over tells the display function to trigger which call getImage function to grab the (as of right now first image but this will change once set images are included) card image and display in a little box for the user to see.

### Server Setup with Express

Initializes an Express server and sets up middleware for parsing URL-encoded bodies with the `body-parser` library. The server listens on port 3000 and logs a message to the console when it starts running, indicating successful initialization.

### validateCollectorNumber Function

Validates the collector's number entered by the user, ensuring it contains only numeric characters. If the validation fails, it alerts the user and clears the input field to prompt for correct input.

### createFolder Function

Creates a new folder based on user input. It checks if the folder name is not empty before proceeding to create a new list item (`<li>`) with the folder name and appending it to the folder list. This function enhances user interaction by allowing dynamic content creation.

### addCard Function

Adds a new card to the card list. It collects values from form inputs, creates a new table row with these values along with a checkbox for selection, and appends this row to the card list. This function demonstrates dynamic DOM manipulation based on user input.

### Checkbox Change Listeners

Sets event listeners on checkboxes to trigger the `handleCheckboxChange` function when their state changes. This function manages the display of the "Remove Cards" button based on whether any checkboxes are checked, enhancing the user experience with interactive elements.

### handleCheckboxChange Function

Evaluates the state of checkboxes within the card list to toggle the visibility of the "Remove Cards" button. This dynamic response to user interaction allows for a cleaner interface, showing options only when relevant.

### addFolder Function

An alternative implementation of a folder creation function that closely resembles `createFolder`, demonstrating how to manage user input and dynamically update the DOM based on that input.

### removeSelectedCards Function

Iterates through checkboxes, removing rows for checked boxes from the card list. This function allows users to manage their card list effectively, removing unwanted entries.

### addToFolder Function

A placeholder function indicating an intended feature to allow users to add selected cards to a specific folder. This function outlines the plan for further development of the application's functionality.

### exportSelectedCards Function

A function that utilizes the checkbox listeners to see what cards the user selects for export to third party sites like online marketplaces or deck-builders. it creates a list based on what cards are selected and then iterates over the list in a helper function that shows the full list to exported in a popup, following the most common formatting seen by the former third party sites.

### Note

The presence of both server setup code and DOM manipulation functions in the same file suggests a blending of server-side and client-side logic, typically seen in full-stack JavaScript applications. However, for execution, the DOM manipulation functions would be part of the client-side codebase, separate from the server-side Express application.


## longbox.html

### Document Structure and Meta

Defines the structure for a web application called "MTG Card Organizer" with responsive design settings. The document includes an embedded style block for immediate custom styles and links to an external stylesheet for comprehensive styling.

### Custom Font and Body Styling

Introduces a custom font named 'Magic' applied to the body and headings, establishing a thematic consistency across the application. The embedded style block also includes specific styles for form elements, navigation, and interactive components like the login link and form.

### Header with Login Link

Features a main heading for the application "ScrollRack" with an interactive login link styled to appear distinct and clickable, positioned within the header for easy access.

### Navigation Bar

Presents a simple navigation bar with links to the Home, About, Download, and Contact pages, facilitating easy navigation within the site.

### Card Addition Section

Contains a form (`#addCardForm`) allowing users to input details about a new card (collector's number, card name, color, mana cost) and submit it via a button that triggers client-side validation and addition functions. This section is designed for user interaction, enabling them to contribute content dynamically.

### Card List Display

Introduces a table structure (`#cardTable`) for displaying added cards with details such as card name, collector's number, color, mana cost, and price. Includes buttons for removing selected cards and adding them to a folder, enhancing the application's interactivity and functionality.

### Folder Management

Provides a UI component for folder management, including a button to add a new folder and an input field for the folder name. The `#folderList` div is designated to display the folders dynamically added by the user.

### Login Form

A hidden login form (`#loginForm`) is revealed upon clicking the login link, offering fields for username and password and a login button. This form is styled to float above the rest of the content, with a dark background and white text for visibility.
Also in the login form is the option for the user to reset their password via the email associated with their account, all handled by firebase. The only thing needed by the developer is to call firebase.auth().sendPasswordResetEmail("account_email").

### Footer

Concludes the document with a simple footer containing the application's name, reinforcing the brand and providing a tidy end to the page layout.

### JavaScript Integration

Links to an external JavaScript file (`longbox.js`) that contains the logic for card and folder management, along with embedded script functions for showing the login form and processing login actions. This setup demonstrates the integration of client-side scripting to enhance the application's interactivity and user experience.


## longbox.css

### Global Styles

Defines the global style for the application using the 'Magic' custom font, setting a dark background color (#333333) and white text color for high contrast and readability. It also standardizes the margin, padding, and box-sizing across all elements.

### Header Style

Styles the `h1` element to stand out with the 'Magic' font, a green background (#004a04), white text color, padding for spacing, and centered text alignment, enhancing the visual appeal of the application's title.

### Columns Layout

Introduces a flexbox layout for `.columns` with a responsive design that allows `.column.main` and `.column.side` to flexibly adjust their sizes and stack vertically on smaller screens. This structure provides a responsive and adaptable layout for displaying content side by side or stacked, depending on the screen width.

### Responsive Design

Includes a media query for screens with a maximum width of 600px, adjusting the layout of `.column.side` and `.column.main` to stack vertically by setting their width to 100%, ensuring the application remains usable and visually appealing on mobile devices.

### Section Styling

Applies consistent styling to sections like `#addCardSection`, `#cardListSection`, and `#folderSection` with margins, padding, a border, and rounded corners, creating visually distinct areas within the application.

### Form Elements and Buttons

Styles input fields and buttons with consistent margins, padding, and width. Buttons receive additional styling with a green background (#004a04), white text color, and visual feedback on hover, enhancing the user interface's interactivity and visual consistency.

### Table Styling

Ensures readability and visual structure in the `#cardTable` by styling checkboxes, table headers (`th`), and table cells (`td`) for alignment and spacing, facilitating easy reading and interaction with the card list.

### Footer and Navigation Bar

The footer and navigation bar are styled to match the application's overall theme, with the 'Magic' font for branding continuity, a green background (#004a04), and white text. Navigation links are made bold for emphasis, with a hover effect to improve user interaction.

### Folder List and Items

Styles for `#folderList` and `.folder-item` include top margins and bottom margins, respectively, organizing the display of folders in a clear and structured manner, enhancing the application's organizational features.

### Custom Font

Declares the 'Magic' font using the `@font-face` rule, linking to a TrueType Font file (`magic.TTF`), which underscores the thematic design choice across the application.


## download.html

### Document Structure and Metadata

The document starts with a standard HTML5 doctype and defines the character set, viewport settings for responsive design, and the title "Download". It links to an external stylesheet, `longbox.css`, for consistent styling across the website.

### Header

Features a prominent `h1` header "Download Desktop App", directly informing the visitor of the page's purpose. This header is styled according to the global styles defined in `longbox.css`.

### Navigation Bar

Includes a navigation bar with links to the Home, About, Download, and Contact pages, facilitating easy navigation throughout the site. The current page (Download) is highlighted through the active link, providing a visual cue to the user's current location within the site.

### Download Section

Contains a brief instruction "Click the link below to download the desktop application of our website:" followed by a direct download link. This link is intended to initiate the download of a zipped folder (`scrollrack.zip`) containing the desktop application. The use of the `download` attribute suggests that clicking the link will prompt the file download directly, rather than navigating the user away from the page.

### Footer

Concludes the document with a simple footer containing the site's name "ScrollRack", reinforcing the brand identity and providing a clean end to the page layout.

### Styling and Layout

The document's styling is primarily handled by the linked `longbox.css` file, ensuring that the look and feel of the download page are consistent with the rest of the website. The styling would typically include font choices, color schemes, and layout decisions made in the CSS file, applying them to elements like the header, navigation bar, download section, and footer for a cohesive user experience.


## About.html

## Finance.html

The tab leads to a separate page that shows the recent financials for cards that were pulled the night before. When it loads it calls a script to grab from two folders in the real time database. These two folders then populate a a table for the winners and loser side, more styling is needed as time goes on

### Functionality Cards in Card List

The user is able to switch the printings of cards via an event listener for cards added to the table which carries out the tasks, this section is where "switchPrintings()" is located.

### Document Head

The document starts with the standard HTML5 doctype, specifying language, character set, and viewport settings for responsive design. The title "About" sets the context for the content of the page. It links to an external stylesheet, `longbox.css`, for consistent styling across the website and includes an embedded style block to customize the appearance of the about section, particularly focusing on text alignment and link color within `#about-section`.

### Header and Navigation

Features a main header "About ScrollRack", introducing the page content. A navigation bar below the header provides links to Home, About, Download, and Contact pages, facilitating site-wide navigation.

### About Section

Centered text in `#about-section` introduces "ScrollRack" as a desktop and web application designed for organizing and managing Magic: The Gathering card collections. It invites users to visit the ScrollRack GitHub repository for more details on development, providing a link styled distinctly to stand out and encourage user interaction.

### Team Section

Presents information about the team behind ScrollRack under "Our Team". It includes images and names of team members (Madeline, Troy, Zak, Christopher), offering a personal touch and building trust with the audience. The layout for team member profiles is not detailed here but would typically involve arranging images and names in a visually appealing manner, likely influenced by styling from `longbox.css`.

### Styling Details

The embedded style block specifically targets the about section, ensuring that the text is centered and links within this section are colored green (`#004a04`) and underlined, enhancing readability and visual appeal. The global stylesheet `longbox.css` is expected to handle the rest of the page's styling, such as the layout, typography, and color scheme, ensuring a consistent look and feel with the rest of the website.

### Conclusion

This HTML document for the "About" page of ScrollRack serves to inform visitors about the application and the people behind it, using a combination of global styles and page-specific adjustments to create an engaging and informative user experience.
