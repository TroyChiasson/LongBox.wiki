

## Introduction

ScrollRack is a web application for organizing Magic: The Gathering cards.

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