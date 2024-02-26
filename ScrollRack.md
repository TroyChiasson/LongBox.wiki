

## Introduction

ScrollRack is a web application for organizing Magic: The Gathering cards.

## Database Design

The application and website both utilize a Firebase Firestore database, with cascading collections for each color combination, then card type, and finally each mana cost (from 0-20). inside every mana cost collection are the documents that should fit that design. 
_i.e. the card **Sol Ring** is under /All_Cards/0_color/colorless/0/artifact/Sol_Ring

### Schema

Firebase uses noSQL and because of this we must use collections. The idea is that we have a collection that sorts all known unique printing's of magic cards and then a collection that has Users. Each user gets an 'id' and they get their own db that houses 'all_user_cards' which just reference our main db with all printings.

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

## Google Cloud Platform Setup/Usage

### Setup of GCP

We went with firebase as our database and website host as it has everything we need to get it running. The best part is that it links with GCP which gives us cloud functions, cloud run, analytics, storage, buckets. As of right now setup involves an invite to our gcp project and then using IAM rights to give permissions to use certain things. To integrate and use on .js, .html, etc. we need several steps
- `install google-cloud-firestore` on terminal
- `install --user firebase-admin` on terminal
- `install google-auth` on terminal
- `gcloud auth application-default` login on terminal

### Usage of GCP/Firebase

It's tricky as of right now to get everything configureed, i.e the Rules on firebase, initiliazing the app, referengin, security, etc. In firther sprints this will be addressed but as of right now it works and it works by following these key things
- `npm install -g firebase-tools` on the terminal of the project
- Then in the project it is important to have our firebaseConfig credentials and then initializeApp(firebaseConfig) before ever referencing firebase, the database, the storage, etc.

#### Examples of usage

`firebase.auth().createUserWithEmailAndPassword(email, password)` - to reference the built in function for user
`firebase.firestore().collection('Users').doc(userId).collection('All_User_cards');` - to reference the database of a user

### Firebase Hosting

We also use firebase to host our website, which can be invoked on the same command line interface to install firebase and its related tools. In the directory of the program you initialize, you type the following after installed firebase tools and logging in.
- firebase init hosting
- Next the cli will walk you through the setup, and in this case we selected our existing project
- Then you create a public directory for the service to see all the files for the webapp
- once everything is setup you can locally host the website for testing with "firebase serve" and then use "firebase deploy" to deploy the site to the web


## Populating our Card and User's Cards Databases


### Populating Database with All Cards

We redone our populating database functionality. formerly we were querying Scryfall.com, filtering data we need, and then sending it to out Firestore database. Now, using MTGJSON.com our "server" computer is able to download a single file with all lines of available magic cards. Using this file, we can filter data we need and send it to our Firestore database. This was done in hopes to speed up the process of propagating our database, removing repeated query calls to a separate website.

### Populating User's Cards Database

A script was made to allow imports from popular websites and applications like TCGPlayer's card scanning app, taking in provided text from the clipboard and manipulating it in a way that allows the selected cards to be added to the users collection.


