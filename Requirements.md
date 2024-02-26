<div align = center>

### This wiki-page consists of the full list of requirements for the system and their respective issues.

Note: for each user story there is also a similar srs requirement. However, the user story is the one used in issues.

</div>

# User Stories

- As a user, I want to have a system that counts the number of people in the room, so that I don't have to do it manually. #1 

- As a user, I want to receive an alert if the device loses connection to the WiFi, so that I can reconnect it. #2 #10

- As a user, I want to be able to see the temperature in the room, so that it does not get to warm. #3 #4 

- As a user I want to receive an alert if the room is too loud, so that I can know when I have to lower the volume. #5 

- As a user I want to be able to know the humidity in the room, so that I can regulate it. #6 #18

- As a user, I want to be alerted if the humidity exceeds the set limit, so that I know when to start the dehumidifier. #7 

- As a user, I want to be able to see how many people are in the room, so that I can follow the regulations. #8 #9 

- As a user, I want to be able to see how loud it is in the room, so that it does not get to loud. #11 #33

- As a user, I want to be able to set a limit on the humidity level, so that I can be comfortable. #12 

- As a user, I want to be able to set a temperature limit, so that I can have a comfortable room environment. #13 

- As a user, I want to be set a limit on how many people are allowed inside a room, so that I can follow the room guidelines. #14 

- As a user I want to be able to set an acceptable level of loudness, so that is not too loud in the room. #15 

- As a user, I want to be alerted when the amount of people exceeds the set limit, so that I know when the intended amount of people allowed is exceeded. #16 #17  

- As a user, I want to receive an alert if the temperature is above the acceptable, so that I know I need to regulate it. #19 

- As a user, I want to be able to manually increase or decrease the amount of people allowed in the room, so that I can adjust it in case of faulty detections. #21 #66

- As a user, I want to be able to change the broker IP address within the app, so that it can adapt in case the broker uses a different one. #47 

- As a user, I want the Terminal to have a GUI that displays important information so that I can easily see the state of the room at any point. #50

# Functional Requirements
- The system shall count the number of people in the room. https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/1

- The system shall measure the temperature in the room. https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/3

- The system shall measure the humidity level in the room. https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/6

- The system shall measure the decibel level in the room. https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/11

- The system shall display the current amount of people in the room. https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/8 https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/9

- The system shall display the current temperature in the room. https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/4

- The system shall display the humidity in the room. https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/18

- The system shall allow the user to set a maximum of people in the room https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/14

- The system shall give an alert if the maximum of people is exceeded https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/16 https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/17

- The system shall allow the user to set an acceptable range of temperatures https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/13

- The system shall give an alert if the temperature is above the acceptable https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/19

- The system shall allow the user to set an acceptable level of humidity https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/12

- The system shall give an alert if the acceptable level of humidity is exceeded. https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/7

- The system shall allow the user to set an acceptable level of loudness. https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/15

- The system shall give an alert if the acceptable level of loudness is exceeded. https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/5

- The system shall give an alert if it loses connection. https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/2 https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/10

# Constraints 

- The system will have the WIO terminal communicate with an application through a broker.

- The system will not work if the connection to the WIO terminal is lost.

- The system should be done before the 24th of May 2023.

# Domain Assumptions

- We assume that the system will be placed in a room with accessible Wi-Fi connection.

- We assume that the system device and application device is connected to the same Wi-Fi.

- We assume that the Wi-Fi used has a mqtt broker running.