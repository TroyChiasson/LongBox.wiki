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
