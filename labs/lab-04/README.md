# Lab 4 – CONNECT: Architecture Showcase

- Team name:
- Members' GitHub usernames:
- Project name and selected challenge:
- Project specification link:

## Before the lab: one block per member

Each member completes one row using their own GitHub account.

| GitHub username | Block I am responsible for | What it receives and what it sends | One way it could fail |
| --------------- | -------------------------- | ---------------------------------- | --------------------- |
|      DUCDUCDUC38           |        Microcontroller unit,power                    |         receive data from sensor, sends power and data to   dashboard                         |         low temperature inside fridge              |

## 1. Architecture

Requirement (with a value, a unit and a condition):

![Block diagram](dlabs/lab-04/diagram.svg)

| ID  | From → to | Type (analog, digital, control or power) | What passes | Agreed by (two usernames) |
| --- | --------- | ---------------------------------------- | ----------- | ------------------------- |
|  C1   |     sensor -> MCU      |       analog                                   |    sensor raw data         |    PVM, PTD                       |
|     |           |                                          |             |                           |
|     |           |                                          |             |                           |

## 2. Failures and test plan

| Connection | Failure or mismatch | What the system should do | How we will test it | Expected result |
| ---------- | ------------------- | ------------------------- | ------------------- | --------------- |
| Sensor → ESP32 | Temperature or humidity sensor disconnected | Detect missing readings and notify the user | Disconnect the sensor while the system is running | System identifies missing sensor data and avoids unreliable predictions |
| Sensor → ESP32 | Incorrect or abnormal sensor readings | Detect readings outside the valid operating range | Simulate unusually high or low temperature and humidity | Abnormal readings are detected and flagged |
| ESP32 → Data (Wi-Fi) | Wi-Fi connection lost | Attempt to reconnect and retain available data until connection is restored | Disconnect Wi-Fi while the system is running | System reconnects and sends the latest available data |
| User → Detection model | Blurry or unclear fruit image | Ask the user to upload a clearer image | Upload blurry or poorly lit fruit images | System identifies unsuitable images and requests another |
| User → Data | Missing or incorrect fruit information | Request the user to complete required information | Leave required fields empty or enter invalid values | System prevents incomplete information from being processed |
| Detection model + Sensor → Data | AI receives incomplete or inconsistent inputs | Flag missing inputs and avoid generating unreliable predictions | Test with missing image, sensor data, or user information | System identifies incomplete inputs and handles them appropriately |
| Data → Dashboard | Prediction fails or is not updated | Display an error or the last valid prediction | Interrupt the prediction process or prevent data transmission | Dashboard indicates that the prediction is unavailable or outdated |
| Dashboard → User's phone | Dashboard cannot update the app | Retry communication and notify the user when data is unavailable | Disconnect the phone from the internet or interrupt dashboard communication | App indicates connection problems and updates when communication resumes |
| Power → System / Local alarm | Power supply failure or buzzer malfunction | Detect the failure where possible and indicate that the system is unavailable | Interrupt power or test the buzzer independently | System failure is identified; buzzer operates when its configured alert condition is met |


## 3. Progress and next steps

- Project progress since the last project progress report:
- Current difficulty:
- Next task and responsible member:
- Parts or materials needed:

## Contributions

| GitHub username | Contribution | One decision I can explain |
| --------------- | ------------ | -------------------------- |
|                 |              |                            |

## Sources and AI use

List your sources. If you used AI, name the tool, give the main prompts, and explain how you used and checked the output. Otherwise, write “No AI used.”
