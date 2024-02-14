# Lab 6 Report - Moving with Purpose: Sensing and Mobility *****Incomplete***

Group members:
* Anastasia Myers
* Lauren Shackleford
* Rebecca Stacy

Date: 2/22/2024

## Summary

The purpose of this lab was to introduce the ultrasonic sensor. In this case, the sensor is used on a robot to sense how far away obstacles are and therefore avoid collisions. We also learned how to use an H-bridge to connect the motor to the Arduino and to control its speed and direction. 


## Equipment
- Computer to run Arduino IDE
- Sparkfun Inventor's Kit
  - RedBoard
  - Ultrasonic sensor HC-SR04
  - Dual TB6612FNG, H-Bridge Motor
  - Two motors
  - Optional: wheel for each motor 

## Testing, Design, and Methods

### Part 1 - Learn to Listen
1. Connect the RedBoard to a computer and the Arduino IDE.
2. Connect the ultrasonic sensor to the RedBoard as shown below:

![image](https://github.com/laurshack/BAE305-SP24-Lab6/assets/156240511/835200f0-72ad-4e2d-8185-e4125e8a54f5)

3. Program an algorithm to read the distance of an object from the sensor using the code below: 
( https://projecthub.arduino.cc/Isaac100/getting-started-with-the-hc-sr04-ultrasonic-sensor-7cabe1)

```
/*
 * HC-SR04 example sketch
 *
 * https://create.arduino.cc/projecthub/Isaac100/getting-started-with-the-hc-sr04-ultrasonic-sensor-036380
 *
 * by Isaac100
 */

const int trigPin = 9;
const int echoPin = 10;

float duration, distance;

void setup() {
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  Serial.begin(9600);
}

void loop() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);
  distance = (duration*.0343)/2;
  Serial.print("Distance: ");
  Serial.println(distance);
  delay(100);
}

```

4. Use a ruler to test the accuracy of the algorithm. 

### Part 2 - Move It
1. Build the circuit below:

![image](https://github.com/laurshack/BAE305-SP24-Lab6/assets/156240511/89fdc755-e06f-41cb-9e2e-fa860e47c16a)


2. Write a program to control the movement of the motors.

```

```

3. Adjust the code to move both motors at 3 different speeds. 

```

```
4. Adjust the code to move the robot left, right, and backwards. 

```

```
5. Adjust the code to incorporate the ultrasonic sensor so that the robot stops when within 10cm of an obstacle. 

```

```


## Results

### Part 1 - Learn to Listen
- What is the resolution of this sensing system?
> This sensing system is not very precise. When the object was very close to the sensor, the measured distance was within a couple millimeters of the sensed distance, but as we moved the object farther away, the program became less accurate. 

Table 1 - Measured vs reported distances (measured from back of sensor)

| Reported by Program (cm) | Measured by ruler (cm) |
|:------------------------:|:------------------:|
|   2.97                   |  2.7               |
|   2.97                   |  3.0               |
|   3.62                   |  6.3               |
|   8.79                   |  9.7               |
|   12.47                  |  13.5              |

### Part 2 - Move It

Questions: What is the minimum speed number for the motors to move forward? 30

## Discussion



## Conclusion


