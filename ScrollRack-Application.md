## app.html

### HTML Structure

Defines the structure for the main page of the ScrollRack application, incorporating elements for user interaction such as card addition, card listing, and user login. It includes links to external CSS for styling and JavaScript for functionality.

### Header

The header section contains the main title "ScrollRack" and a login button. It serves as the introductory element of the page, offering a clear navigation point for user authentication.

### Navigation Bar

A navigation bar is provided, using an unordered list within a `<nav>` tag to facilitate movement between different sections of the site (Home, Folders, Prices, About). This element enhances site navigability and user experience.

### Main Content: Add a New Card

This section is dedicated to adding new cards to the ScrollRack database. It includes a form (`#addCardForm`) with input fields for the collector's number, card name, color, and mana cost of the card, along with a submit button that triggers validation and addition functions. This interactive feature allows users to contribute to the site's content dynamically.

### Card List

Displays a table (`#cardTable`) structured to list cards with details such as card name, collector's number, color, mana cost, and price. Includes functionality to remove selected cards or add them to a folder, enhancing user interaction with listed content.

### Login Modal

The login modal (`#loginModal`) is a hidden form that appears upon user action. It contains input fields for email and password, along with a login button, providing a secure method for user authentication.

### Footer

A simple footer with the text "ScrollRack" marks the document's end, maintaining brand consistency and providing a clean closure to the page layout.

### External Resources

The document links to an external CSS file (`app.css`) for visual styling and a JavaScript file (`app.js`) to enable the interactive features described, ensuring a cohesive and functional user experience.

## app.css

### Body Styling

The global style for the body sets the 'Magic' font, applies a dark background color (#333333), white text color, and resets margin and padding to ensure a consistent layout across different browsers. Box sizing is set to border-box to include padding and border in the element's total width and height.

### Header

The `h1` tag and `.header` class are styled to align with the site's magical theme, using the 'Magic' font, a green background (#004a04), white text, and center alignment for text. The header is positioned relative to its container, with the login button absolutely positioned to the right.

### Main Column

Defines the full width for the main content column, ensuring that the layout is responsive and utilizes the available screen space effectively.

### Checkbox and Button Styles

Checkboxes within the `#cardTable` are styled with margin and vertical alignment for better visual integration with other table elements. Buttons inherit the 'Magic' font, are styled with a green background that darkens on hover, and have rounded corners for a polished look.

### Input and Button Adjustments

Text inputs and buttons receive consistent margin, padding, and width styling to ensure uniformity and ease of use across the form elements.

### Table Styling

The `#cardTable` headers (`th`) and cells (`td`) are styled with padding for readability and alignment, enhancing the data presentation within the card list.

### Font Definition

The `@font-face` rule is used to define the 'Magic' custom font, pointing to a TrueType font file (`magic.TTF`), ensuring the unique typography is applied throughout the site.

### Footer

The footer is styled consistently with the header, using the 'Magic' font, a green background, white text, and centered text alignment, providing a cohesive look and feel to the bottom of the page.

### Navigation Bar

Styles for the navigation bar (`nav`) and its elements (ul, li, a) ensure visual consistency with the site's theme, using the 'Magic' font where applicable, a green background, white text, and bold, larger text for links without text decoration.

### Content Sections

The `#addCardSection`, `#cardListSection`, and `#folderSection` are styled with margins, padding, border, and border-radius for visually distinct areas that enhance user interaction and content focus.

### Modal

The modal and its content are styled to appear as an overlay with a semi-transparent black background. The `.modal-content` has a centered layout, a gray background, and a border, creating a distinct dialog box for user interactions like login.

### Close Button

The close button (`close`) within modals is styled for clear visibility and interaction feedback, changing color on hover or focus to indicate its functionality.

## app.js

### validateCollectorNumber Function

This function ensures that the collector's number input by the user is valid, containing only numeric characters. If the input is not valid, it alerts the user and clears the input field, preventing the addition of invalid or incorrectly formatted collector numbers.

### addCard Function

Facilitates the addition of a new card to the card list table. It collects input values for the collector's number, card name, color, and mana cost from the form, creates a new table row with this information along with a checkbox for selection, and appends the row to the card list. After adding the card, it clears the input fields to ready the form for another entry.

### Checkbox Change Listeners

Sets up event listeners for all checkboxes within the card list. When a checkbox's state changes, it triggers the `handleCheckboxChange` function to determine if the "Remove Cards" button should be displayed or hidden based on whether any checkboxes are checked.

### handleCheckboxChange Function

Checks all checkboxes within the card list. If at least one is selected, the "Remove Cards" button is made visible, allowing the user to remove selected cards. If none are selected, the button is hidden again.

### removeSelectedCards Function

Iterates over all checkboxes, removing the parent table row of each checked checkbox from the card list. This function allows users to delete entries they no longer wish to keep.

### showTab Function

Controls the display of tabbed content on the page. It hides all elements with the "tabcontent" class and then displays the content associated with a specified tab name. This improves the user experience by allowing for organized content navigation.

### Modal Display Logic

Upon the page's load, event listeners are set up for the login modal's display control. The login button opens the modal, the close button hides it, and clicking outside the modal also causes it to close. This logic enhances user interaction with modal elements, providing intuitive control over modal visibility.


## folders.html

### HTML Structure

This file defines the structure and layout of the ScrollRack web page focused on folder management. It includes sections for the header, navigation bar, folder addition, folder listing, and a login modal. The document also links to an external CSS file for styling and a JavaScript file for interactivity.

### Header

The `.header` class contains the page's main heading "Folders" and a login button. This section serves as the introduction and entry point for user authentication.

### Navigation Bar

A navigation bar is implemented with an unordered list within a `<nav>` element. It provides links to the Home, Folders, Prices, and About pages, facilitating easy navigation across the website.

### Adding Folders

The `#addFolderSection` allows users to input a new folder name and add it to their list by clicking the "Add Folder" button. This interactive feature is designed for user-generated content organization.

### Folder Listing

An unordered list with the ID `#folderList` is designated to display the folders dynamically added by the user. This part of the HTML document is intended to be populated through JavaScript based on user actions or existing data.

### Login Modal

The `#loginModal` section provides a hidden modal form that appears when the user initiates a login action. It contains input fields for email and password, along with a login button to submit credentials. The modal also includes a close button for dismissing the form.

### Footer

A simple footer is included at the bottom of the page, containing the text "ScrollRack" to mark the end of the document and reinforce the site's branding.

### External Resources

Links to an external CSS file (`folders.css`) for styling and a JavaScript file (`folders.js`) for functionality, such as creating folders and handling login actions, are included in the `<head>` and before the closing `<body>` tag, respectively.

## folder.css

### Font Definition

Defines a custom font named 'Magic' with the `@font-face` rule, specifying the font's source as a TrueType font file (`magic.TTF`). This custom font is applied throughout the document to enhance thematic consistency.

### Body Styling

Sets the global default styles for the body element, including the custom 'Magic' font family, a dark background color (#333333), white text color (#FFFFFF), and basic box sizing for consistent padding and margin behavior.

### Headers

The `h1` selector is styled specifically with the 'Magic' font, a distinct green background color (#004a04), white text, padding for space around the text, and centered text alignment for prominence.

### Header Class

Styles for the `.header` class focus on centering content and positioning it relative to its container, allowing for flexible layout design, especially in combination with other elements like navigation buttons.

### Navigation Bar

The navigation bar (`nav`) and its elements (ul, li, a) are styled to match the site's theme with the 'Magic' font, green background (#004a04), white text, and no text decoration for links to ensure readability and visual consistency.

### Buttons

Button elements are uniformly styled with the 'Magic' font, a green background that changes to a darker shade on hover (#003102), rounded borders, and cursor changes to a pointer to indicate interactivity.

### Login Button Positioning

The `#loginButton` is positioned absolutely to the right of its container, with vertical centering achieved through transform, indicating a dedicated area for user authentication actions.

### Modal

The `.modal` class defines a hidden, fixed-position overlay that becomes visible upon activation, with a semi-transparent background. The `.modal-content` within it is styled with a light gray background, centered with margin and padding, and bordered for clarity.

### Close Button

The `.close` button within modals offers a clear interaction point for closing, styled with a lighter color that changes to black on hover/focus for visual feedback.

### Folder Addition Section

The `#addFolderSection` emphasizes user interaction with center-aligned text and padding, styled consistently with the site's theme for adding new folder names.

### Folder List

The `#folderList` and its items (`li`) remove default list styling for a cleaner look, with white text color for visibility against the dark background theme.

### Footer

The footer is consistently styled with the 'Magic' font, green background, white text, and centered text alignment, wrapping up the document with a cohesive visual end.

## folders.js

### createFolder Function

This function is triggered when a user attempts to add a new folder. It retrieves the folder name input by the user, validates to ensure it's not empty (showing an alert if it is), creates a new list item (`<li>`) with the folder name, and appends this item to the existing list of folders (`#folderList`). Finally, it clears the input field to ready it for the next entry. This process allows for dynamic addition of content based on user input, enhancing interactivity and user engagement on the page.

### showTab Function

The `showTab` function is designed to enhance the page's interactivity by controlling the display of tabbed content. It hides all elements with the class name "tabcontent" and then displays the content associated with the tab that the user selects. This is achieved by looping through all elements of class "tabcontent," setting their display style to "none" to hide them, and then finding the specific tab content by ID and setting its display style to "block" to show it. This functionality supports a more organized and user-friendly interface, especially in applications with multiple sections of content accessible via tabs.

