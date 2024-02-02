

## Introduction

ScrollRack is a web application for organizing Magic: The Gathering cards.

## longbox.js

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


## Database Design

The application and website both utilize a Firebase Firestore database, with cascading collections for each color combination, then card type, and finally each mana cost (from 0-20). inside every mana cost collection are the documents that should fit that design. 
_i.e. the card **Sol Ring** is under 0-color -> artifact -> 1 -> Sol Ring_

### Schema

One table contain the list of all the user's cards (`user_cards`), which has primary keys `set_name` `collector_code` that are also foreign keys in the `api_dump` table. The `api_dump` table contains one entry for each datapoint in the Scryfall API (~450k objects).

![EER](https://github.com/TroyChiasson/LongBox/assets/80844548/7ab379c8-ad8a-42a1-a037-32d87f88aa2d)

### Views

There are two basic views for each table that simply displays all entries within.

![API_Datapoints](https://github.com/TroyChiasson/LongBox/assets/80844548/b5cd0d2a-2c9c-4840-bb4c-568a9328a514)

![User's Cards](https://github.com/TroyChiasson/LongBox/assets/80844548/506b8174-e96e-4270-b582-3dceb76ceab2)


## Scryfall API

Using the API avaiable on Scryfall.com, we are able to search for cards by different characteristics.

Here is a search for a card by its exact name, Mana Crypt.

![image](https://github.com/TroyChiasson/LongBox/assets/45201515/d62c9bbb-e63d-42b4-9833-d58f77681988)

## Card Recognition
Using Python and the openCV library, a camera is used to view the world in which a card is placed in its field of view.

As of the second sprint, we've focused on decreasing the field of view to the section that contains the name of the card. Using recog.py, video is prepped to take a snapshot of the camera's view when the user specifies. When this happens, what can be read by the optical character recognition software is saved to a text file. This text file will create a new line for each snapshot of text. Using a common text function, each line is compared and tokenized to see the most occurring words shared between each line. Using an adaptive threshold on the maximum frequency of the words, an assumed card name is generated to be used in our search.

## Machine Design

### Framework
![](https://github.com/TroyChiasson/LongBox/blob/main/backRear.PNG)
![](https://github.com/TroyChiasson/LongBox/blob/main/rightFrontal.PNG)
![](https://github.com/TroyChiasson/LongBox/blob/main/LeftFrontal.PNG)

## Arduino Controls

Arduino utilizes a type of C++ code and it comes with built in functions for sending info over usb to a seperate computer. You use `digitalRead` on the arduino and `Serial` on the computer to be able to send information via usb. Then having a start button and a loop to count scanned cards and you are able to control the arduino.

### Libraries

It is import to have `stepper.h` in the arduino control script to be able to use the motors.

### Controlling motors

We have to assign a `step` and `direction` that matches the pins on the arduino for each stepper motor we have plugged into it. Once these are set you need to initialize the motors being used with `stepper()`. Then in our loop for counting cards, every 5 cards we can move the stepper motor by declaring a `step` and direction. So each step will raise or lower the platforms.