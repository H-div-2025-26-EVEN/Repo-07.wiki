* GATHERING PERTINENT INFORMATION

** Pertinent Information about Zombie Maze Bot

The Zombie Maze Bot is a robotics and M2M communication based project. It uses a 2WD robot car, ESP32 controllers, BO motors, L298N motor driver, ultrasonic sensor, SG90 servo motors, laptop game interface and mobile webpage control.

The main purpose of gathering pertinent information is to understand the working principles of the components used in the project before starting the final design. This helps in selecting correct components, understanding their functions, identifying limitations and improving the reliability of the system.

In this project, information was gathered about:

| Sl.No | Area Studied | Purpose in Project |
|-
| 1 | Robot movement system | To understand how the 2WD bot moves using BO motors |
| 2 | ESP32 Wi-Fi webpage control | To control the bot using mobile phone through IP address |
| 3 | L298N motor driver | To control the direction of BO motors |
| 4 | Ultrasonic sensor | To detect zombie or obstacle in front of the bot |
| 5 | SG90 servo motor | To open the zombie gates |
| 6 | Laptop-based web game | To create user interaction before opening gate |
| 7 | M2M communication | To communicate between mobile, laptop and ESP32 |
| 8 | Foam board maze structure | To build a lightweight and low-cost maze |

---

** 1. Robot Control Systems Used

A robot can be controlled in different ways depending on the project requirement. For the Zombie Maze Bot, mobile-based control using ESP32 webpage is selected.

| Sl.No | Control System | Description | Use in Our Project |
|-
| 1 | Manual wired control | Robot is controlled using physical switches and wires | Not used because it does not show wireless communication |
| 2 | Bluetooth control | Robot receives commands from mobile using Bluetooth | Possible option but not selected |
| 3 | Wi-Fi webpage control | ESP32 creates an IP address webpage and mobile controls the bot | Used for bot movement control |
| 4 | Fully automatic control | Robot moves automatically using sensors | Not used in final bot movement |
| 5 | Game-based control | A game result controls another system | Used to open zombie gates using laptop game |

*** Selected Control Method

The selected control method for the bot is:

#+BEGIN_EXAMPLE
ESP32 Wi-Fi Webpage Control
#+END_EXAMPLE

The ESP32 creates an IP address. The mobile phone connects to the ESP32 and opens the webpage. The webpage contains buttons such as Forward, Backward, Left, Right and Stop. When the user presses a button, the ESP32 receives the command and controls the L298N motor driver.

---

** 2. Basic Components of the Zombie Maze Bot

| Sl.No | Component | Description | Electronics | Mechanical | Link / Reference |
|-
| 1 | 2WD car kit | It is the main body of the bot. It holds motors, wheels and electronic components. | No | Yes | https://create.arduino.cc/projecthub |
| 2 | BO motors | BO motors provide movement to the robot. They rotate the wheels and help the bot move forward, backward, left and right. | Yes | Yes | https://en.wikipedia.org/wiki/DC_motor |
| 3 | ESP32 for bot control | ESP32 is used as the main controller for the bot. It creates an IP webpage and receives commands from the mobile phone. | Yes | No | https://docs.espressif.com |
| 4 | L298N motor driver | It acts as an interface between ESP32 and BO motors. It controls motor direction and movement. | Yes | No | https://lastminuteengineers.com/l298n-dc-stepper-driver-arduino-tutorial/ |
| 5 | Ultrasonic sensor | It detects zombie or obstacle in front of the bot by measuring distance using sound waves. | Yes | No | https://www.electronicwings.com/arduino/ultrasonic-sensor-hc-sr04-interfacing-with-arduino |
| 6 | ESP32 for maze control | This ESP32 receives the signal from the laptop game and controls the servo motors. | Yes | No | https://docs.espressif.com |
| 7 | SG90 servo motor | It rotates to open the zombie gate when the user wins the game. | Yes | Yes | https://components101.com/motors/servo-motor-basics-pinout-datasheet |
| 8 | 12V power bank | It powers the bot section including motor driver and bot electronics. | Yes | No | - |
| 9 | External 5V adapter | It powers the SG90 servo motors separately for stable operation. | Yes | No | - |
| 10 | Breadboard | It is used for temporary electronic connections in the maze circuit. | Yes | No | - |
| 11 | Jumper wires | Jumper wires are used for connecting ESP32, sensors, motor driver and servo motors. | Yes | No | - |
| 12 | Foam board | Foam board is used to build the maze base and maze borders. | No | Yes | - |
| 13 | Nylon rod stands | Nylon rods are used as stands to support the maze structure. | No | Yes | - |
| 14 | L-shape steel clips | These are used to attach maze borders to the base. | No | Yes | - |
| 15 | Nuts and screws | These are used for fixing clips and mechanical parts. | No | Yes | - |
| 16 | Laptop | Laptop is used to run the zombie mini game. | Yes | No | - |
| 17 | Mobile phone | Mobile phone is used to control the bot using ESP32 IP webpage. | Yes | No | - |
| 18 | Electric glue gun | It is used as an assembly tool for fixing lightweight parts. | No | Yes | - |

---

** 3. Electric Actuators and Motion Components

Actuators are devices that convert electrical energy into mechanical motion. In our Zombie Maze Bot, BO motors and SG90 servo motors act as actuators.

| Sl.No | Actuator / Motion Component | Description | Use in Our Project |
|-
| 1 | BO motor | A BO motor is a small DC geared motor used in robot cars. It provides wheel rotation and movement. | Used for bot movement |
| 2 | SG90 servo motor | A servo motor rotates to a fixed angle based on PWM signal. | Used to open zombie gates |
| 3 | L298N motor driver | It controls the direction and speed of DC motors using low-current signals from ESP32. | Used to control BO motors |
| 4 | Wheels | Wheels convert motor rotation into bot movement. | Used for movement inside maze |
| 5 | Servo horn | It is attached to the servo shaft and helps move the zombie gate. | Used in gate mechanism |

---

** 4. Sensors Used in the Project

Sensors are used to detect changes in the surroundings. In this project, the ultrasonic sensor is used to detect the zombie or obstacle in front of the bot.

| Sl.No | Sensor | Working Principle | Use in Project | Electronics | Mechanical |
|-
| 1 | Ultrasonic sensor | Sends ultrasonic sound waves and measures the time taken for echo to return | Detects zombie or obstacle in front of bot | Yes | No |

*** Ultrasonic Sensor Working

The ultrasonic sensor works using sound waves.

#+BEGIN_EXAMPLE
Distance = (Speed of Sound x Time) / 2
#+END_EXAMPLE

It sends a sound pulse and waits for the reflected signal. Based on the time delay, the ESP32 calculates the distance of the obstacle.

---

** 5. Controllers Used in the Project

Controllers provide intelligence to the system. They receive input signals, process them and generate output signals.

| Sl.No | Controller | Description | Use in Project |
|-
| 1 | ESP32 for bot | Creates Wi-Fi webpage and receives movement commands from mobile | Controls bot movement |
| 2 | ESP32 for maze | Receives signal from laptop game and controls servo motors | Opens zombie gates |
| 3 | Laptop | Runs the game and sends win signal to ESP32 | User interaction |
| 4 | Mobile phone | Opens ESP32 IP webpage and sends bot movement commands | Bot remote control |

---

** 6. Communication System Used

M2M communication means Machine-to-Machine communication. In this project, different devices communicate with each other.

| Sl.No | Communication Path | Description | Purpose |
|-
| 1 | Mobile phone to Bot ESP32 | Mobile opens ESP32 IP webpage and sends movement commands | Controls bot movement |
| 2 | Laptop game to Maze ESP32 | Laptop sends signal after the user wins the game | Opens zombie gate |
| 3 | ESP32 to L298N motor driver | ESP32 sends control signals to motor driver | Moves BO motors |
| 4 | ESP32 to SG90 servo motor | ESP32 sends PWM signal to servo motor | Opens zombie gate |

*** M2M Communication Flow

#+BEGIN_EXAMPLE
Mobile Phone → Bot ESP32 → L298N Motor Driver → BO Motors → Bot Movement
#+END_EXAMPLE

#+BEGIN_EXAMPLE
Laptop Game → Maze ESP32 → SG90 Servo Motor → Zombie Gate Opens
#+END_EXAMPLE

---

** 7. Existing Technologies Related to the Project

| Sl.No | Existing Technology | Description | Relation to Our Project |
|-
| 1 | Wi-Fi controlled robot | Robot controlled using webpage or mobile application | Used in bot control |
| 2 | Bluetooth controlled robot | Robot controlled using Bluetooth signals | Alternative to Wi-Fi control |
| 3 | Obstacle avoiding robot | Robot detects obstacles using ultrasonic sensor | Used for zombie detection |
| 4 | Servo gate mechanism | Servo motor opens or closes a small gate | Used for zombie gate opening |
| 5 | Web-based games | Games created using HTML, CSS and JavaScript | Used for laptop game |
| 6 | IoT control system | Devices controlled using internet or local network | Used through ESP32 IP webpage |

---

** 8. Working Principle Identified

| Sl.No | System | Working Principle |
|-
| 1 | Bot movement | ESP32 receives webpage commands and sends signals to L298N motor driver |
| 2 | Motor driving | L298N motor driver supplies required current to BO motors |
| 3 | Obstacle detection | Ultrasonic sensor detects zombie or obstacle distance |
| 4 | Game interaction | User plays laptop game to unlock zombie gate |
| 5 | Gate opening | ESP32 sends PWM signal to SG90 servo motor |
| 6 | Maze structure | Foam board creates lightweight maze path and borders |
| 7 | Power system | 12V power bank powers bot and 5V adapter powers servo motors |

---

** 9. Direct Solutions Available

| Sl.No | Solution | Description | Selection Status |
|-
| 1 | Fully wired robot control | Robot controlled using wired switches | Not selected |
| 2 | Bluetooth controlled robot | Robot controlled using Bluetooth mobile app | Not selected |
| 3 | ESP32 Wi-Fi webpage robot | Robot controlled using mobile browser and IP address | Selected |
| 4 | Fully automatic line follower robot | Robot follows black line using IR sensor | Not selected in final version |
| 5 | Game-based gate opening system | Laptop game result controls servo gate | Selected |
| 6 | Manual gate opening | User opens gate by hand | Not selected |

---

** 10. Final Selected System

The final selected system is:

#+BEGIN_EXAMPLE
ESP32 Webpage Controlled Zombie Maze Bot with Game-Based Servo Gate Opening
#+END_EXAMPLE

The system has two main parts:

| Section | Components | Function |
|-
| Bot section | 2WD car kit, BO motors, ESP32, L298N, ultrasonic sensor, 12V power bank | Mobile-controlled bot movement |
| Maze section | ESP32, SG90 servo motors, laptop game, 5V adapter, foam board maze | Game-based zombie gate opening |

---

** 11. System Working Sequence

| Step | Working Description |
|-
| 1 | Bot ESP32 creates an IP address webpage. |
| 2 | Mobile phone connects to the ESP32 webpage. |
| 3 | User controls the bot using webpage buttons. |
| 4 | Bot moves inside the foam board maze. |
| 5 | Ultrasonic sensor detects zombie or obstacle. |
| 6 | User stops the bot near zombie gate. |
| 7 | User plays zombie game on laptop. |
| 8 | If user wins, laptop sends signal to maze ESP32. |
| 9 | Maze ESP32 rotates SG90 servo motor. |
| 10 | Zombie gate opens. |
| 11 | Bot continues moving through the maze. |
| 12 | Process repeats for remaining zombie gates. |

---

** 12. References

| Sl.No | Reference Area | Link |
|-
| 1 | ESP32 documentation | https://docs.espressif.com |
| 2 | ESP32 Arduino Wi-Fi | https://docs.espressif.com/projects/arduino-esp32/en/latest/api/wifi.html |
| 3 | L298N motor driver tutorial | https://lastminuteengineers.com/l298n-dc-stepper-driver-arduino-tutorial/ |
| 4 | Ultrasonic sensor HC-SR04 | https://www.electronicwings.com/arduino/ultrasonic-sensor-hc-sr04-interfacing-with-arduino |
| 5 | SG90 servo motor | https://components101.com/motors/servo-motor-basics-pinout-datasheet |
| 6 | Arduino Project Hub | https://create.arduino.cc/projecthub |
| 7 | Arduino Forum | https://forum.arduino.cc |
| 8 | HTML, CSS and JavaScript tutorials | https://www.w3schools.com |

---

** 13. Conclusion

The information gathered helped in understanding the important components and technologies required for the Zombie Maze Bot project.

The project uses a 2WD bot controlled through an ESP32 IP webpage, an ultrasonic sensor for zombie detection, L298N motor driver for BO motor control, and SG90 servo motors for zombie gate opening.

The laptop-based game adds user interaction. When the user wins the game, the laptop sends a signal to the maze ESP32, which activates the servo motor and opens the zombie gate.

This system combines robotics, M2M communication, web control, sensor detection, servo automation and interactive game design in a low-cost and student-friendly way.
