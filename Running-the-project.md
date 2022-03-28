# Running the project

## Software needed

* [Arduino](https://www.arduino.cc/en/software) IDE ( required to install the software on the Arduino )
* Text Editor or any IDE ( optional )
* [Node.js](https://nodejs.org/en/download/) to build and run the frontend locally ( optional )

## Uploading Arduino Sketch

1. Download the latest version of the project from this repo. 
2. Install all the required [Arduino](https://docs.arduino.cc/software/ide-v1/tutorials/installing-libraries/) libs
3. Open the project with the Arduino IDE
4. If you have never used an ESP32 with the Arduino before you need to [setup](https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/) the IDE first.
5. Select your Board in Tools > Board menu (in my case it’s the ESP32 Dev Module) 
6. Press upload

## Developing locally

The frontend can be run locally on your machine using the react scripts listed in the package.json file. If you want to deploy a new frontend version to the Arduino you have to do the following:
1. Run `npm run build` in the cli
2. Run `npm run dist` in the cli
3. Now you got a StaticFiles.h and a StaticFiles.ino file in the backend folder. Copy the content of *.ino file to the .h file and save the changes.
4. Delete the StaticFiles.ino file and upload the Arduino Sketch. The frontend changes should be visible now.
