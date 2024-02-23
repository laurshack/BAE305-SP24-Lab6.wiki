# Lab 6 Report - Moving with Purpose: Sensing and Mobility

Group members:
* Anastasia Myers
* Lauren Shackleford
* Rebecca Stacy

Date: 2/22/2024

## Summary

The purpose of this lab was to introduce ultrasonic sensors, and the use of H-bridges to control motors. In this lab, we also worked with Arduino IDE to explore and operate these new components. The goal of this lab was to integrate the ultrasonic sensor and motors to create a mobile "robot" that would be capable of sensing obstacles and preventing collision. To begin, we created a working sensor that was capable of reporting how far away an object was from our robot. Followed by the attachment of wheels and creation of code which allowed the robot to move on command. The code for movement needed to provide the robot a direction and a speed. After this, the code was altered to include the ultrasonic sensor and make the robot stop if within 10 cm of an obstacle. The most challenging part of this lab was coding for the robot to stop when it sensed an obstacle. 


## Equipment
- Computer to run Arduino IDE
- Sparkfun Inventor's Kit
  - RedBoard
  - Ultrasonic sensor HC-SR04
  - Dual TB6612FNG, H-Bridge Motor Driver
  - Two gear motors
  - Optional: wheel for each motor 

## Testing, Design, and Methods

### Part 1 - Learn to Listen
1. Connect the RedBoard to a computer and the Arduino IDE.
2. Connect the ultrasonic sensor to the RedBoard as shown below:

|![image](https://github.com/laurshack/BAE305-SP24-Lab6/blob/main/Screenshot%202024-02-22%20132343.png)|
|:---:|
| *Figure 1.* Circuit 1 (via https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40/circuit-3b-distance-sensor)

3. Program an algorithm to read the distance of an object from the sensor using the code below, ensuring that the pins used in the code align with those used for the circuit. 

( https://projecthub.arduino.cc/Isaac100/getting-started-with-the-hc-sr04-ultrasonic-sensor-7cabe1)

``` c++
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
1. Build the circuit below, keeping the sensor circuit on the breadboard and excluding the switch. The pins for the sensor can be changed to accommodate the additional circuit (i.e. move echo to pin 6 and trig to pin 5, as used for the code for step 5)

|![image](https://github.com/laurshack/BAE305-SP24-Lab6/blob/main/Screenshot%202024-02-22%20131720.png)|
|:---:|
| *Figure 2.* Circuit 2 (via https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40/circuit-5b-remote-controlled-robot) |

2. Write a program to control the movement of the motors.

Program used 

( https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40/circuit-5b-remote-controlled-robot)

``` c++

const int AIN1 = 13;           
const int AIN2 = 12;           
const int PWMA = 11;           

const int PWMB = 10;           
const int BIN2 = 9;           
const int BIN1 = 8;         

const int driveTime = 20;                              
const int turnTime = 8;   

String botDirection;           
String distance;               

/********************************************************************************/
void setup()
{

  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  Serial.begin(9600);          

  Serial.println("Enter a direction followed by a distance.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left");
  Serial.println("Example command: f 50");
}

/********************************************************************************/
void loop()
{
  if (digitalRead(7) == LOW)
  {                                                     
    if (Serial.available() > 0)                         
    {
      botDirection = Serial.readStringUntil(' ');       
      distance = Serial.readStringUntil(' ');           

      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(distance.toInt());

      if (botDirection == "f")                         
      {
        rightMotor(200);                               
        leftMotor(200);                                 
        delay(driveTime * distance.toInt());           
        rightMotor(0);                                  
        leftMotor(0);                                  
      }
      else if (botDirection == "b")                    
      {
        rightMotor(-200);                              
        leftMotor(-200);                               
        delay(driveTime * distance.toInt());           
        rightMotor(0);                                  
        leftMotor(0);                                  
      }
      else if (botDirection == "r")                     
      {
        rightMotor(-200);                               
        leftMotor(255);                                 
        delay(turnTime * distance.toInt());             
        rightMotor(0);                                  
        leftMotor(0);                                  
      }
      else if (botDirection == "l")                  
      {
        rightMotor(255);                                
        leftMotor(-200);                                
        delay(turnTime * distance.toInt());             
        rightMotor(0);                                  
        leftMotor(0);                                   
      }
    }
  }
  else
  {
    rightMotor(0);                                  
    leftMotor(0);                                   
  }
}
/********************************************************************************/
void rightMotor(int motorSpeed)                       
{
  if (motorSpeed > 0)                                 
  {
    digitalWrite(AIN1, HIGH);                         
    digitalWrite(AIN2, LOW);                          
  }
  else if (motorSpeed < 0)                            
  {
    digitalWrite(AIN1, LOW);                          
    digitalWrite(AIN2, HIGH);                         
  }
  else                                                
  {
    digitalWrite(AIN1, LOW);                          
    digitalWrite(AIN2, LOW);                          
  }
  analogWrite(PWMA, abs(motorSpeed));                 
}

/********************************************************************************/
void leftMotor(int motorSpeed)                        
{
  if (motorSpeed > 0)                                 
  {
    digitalWrite(BIN1, HIGH);                         
    digitalWrite(BIN2, LOW);                         
  }
  else if (motorSpeed < 0)                            
  {
    digitalWrite(BIN1, LOW);                          
    digitalWrite(BIN2, HIGH);                         
  }
  else                                                
  {
    digitalWrite(BIN1, LOW);                         
    digitalWrite(BIN2, LOW);                          
  }
  analogWrite(PWMB, abs(motorSpeed));                 
                       
  }

```

3. Adjust the code to move both motors at 3 different speeds. 

Program edited

( https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40/circuit-5b-remote-controlled-robot)

``` c++

const int AIN1 = 13;           
const int AIN2 = 12;           
const int PWMA = 11;           

const int PWMB = 10;           
const int BIN2 = 9;           
const int BIN1 = 8;         

const int driveTime = 20;                              
const int turnTime = 8;                                  

float duration, distance; 

String botDirection;         
String speed;                  

/********************************************************************************/
void setup()
{
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  Serial.begin(9600);        

  Serial.println("Enter a direction followed by a distance and a speed.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left");
  Serial.println("1 = low, 2 = medium, 3 = high");
  Serial.println("Example command: f 1");

  // pinMode(trigPin, OUTPUT);  
  // pinMode(echoPin, INPUT);  
}

/********************************************************************************/
void loop()
{
  if (true)
  {                                                     
    if (Serial.available() > 0)                         
    {
      botDirection = Serial.readStringUntil(' ');       
      speed = Serial.readStringUntil(' ');             
      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(speed);


      int mSpeed = 0;
      if (speed == "1") {
        mSpeed = 100; 
      } else if (speed == "2") {
        mSpeed = 150; 
      } else if (speed == "3") {
        mSpeed = 200; 
      }

      


      if (botDirection == "f")                         
      {
        rightMotor(mSpeed);                                
        leftMotor(mSpeed);                                 
        
      }
      else if (botDirection == "b")                   
      {
        rightMotor(-mSpeed);                               
        leftMotor(-mSpeed);                                
        
      }
      else if (botDirection == "r")                     
      {
        rightMotor(mSpeed);                               
        leftMotor(-mSpeed);                                 
        
      }
      else if (botDirection == "l")                 
      {
        rightMotor(-mSpeed);                               
        leftMotor(mSpeed);                               
        
      }
    }
  }
  else
  {
    rightMotor(0);                                  
    leftMotor(0);                                  
  }
}
/********************************************************************************/

void rightMotor(int motorSpeed)                       
{
  if (motorSpeed > 0)                                 
  {
    digitalWrite(AIN1, HIGH);                         
    digitalWrite(AIN2, LOW);                          
  }
  else if (motorSpeed < 0)                            
  {
    digitalWrite(AIN1, LOW);                          
    digitalWrite(AIN2, HIGH);                         
  }
  else                                                
  {
    digitalWrite(AIN1, LOW);                          
    digitalWrite(AIN2, LOW);                          
  }
  analogWrite(PWMA, abs(motorSpeed));                 
}

/********************************************************************************/
void leftMotor(int motorSpeed)                        
{
  if (motorSpeed > 0)                                 
  {
    digitalWrite(BIN1, HIGH);                         
    digitalWrite(BIN2, LOW);                         
  }
  else if (motorSpeed < 0)                            
  {
    digitalWrite(BIN1, LOW);                          
    digitalWrite(BIN2, HIGH);                         
  }
  else                                                
  {
    digitalWrite(BIN1, LOW);                         
    digitalWrite(BIN2, LOW);                          
  }
  analogWrite(PWMB, abs(motorSpeed));                 

                          
  }

```
5. Adjust the code to incorporate the ultrasonic sensor so that the robot stops when within 10cm of an obstacle. 

```c++

const int AIN1 = 13;           
const int AIN2 = 12;           
const int PWMA = 11;           

const int PWMB = 10;           
const int BIN2 = 9;           
const int BIN1 = 8;  

const int trigPin = 5;
const int echoPin = 6;       

const int driveTime = 20;                              
const int turnTime = 8;                                  

float duration, distance; 

String botDirection;         
String speed;                  

/********************************************************************************/
void setup()
{
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  Serial.begin(9600);        

  Serial.println("Enter a direction followed by a distance and a speed.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left");
  Serial.println("1 = low, 2 = medium, 3 = high");
  Serial.println("Example command: f 1");

  pinMode(trigPin, OUTPUT);  
  pinMode(echoPin, INPUT);  
}

/********************************************************************************/
void loop()
{
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);
  distance = (duration*.0343)/2;
  Serial.print("Distance: ");
  Serial.println(distance);
  // delay(100); 



  if (distance > 10)
  {                                                     
    if (Serial.available() > 0)                         
    {
      botDirection = Serial.readStringUntil(' ');       
      speed = Serial.readStringUntil(' ');             
      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(speed);


      int mSpeed = 0;
      if (speed == "1") {
        mSpeed = 100; 
      } else if (speed == "2") {
        mSpeed = 150; 
      } else if (speed == "3") {
        mSpeed = 200; 
      }

      


      if (botDirection == "f")                         
      {
        rightMotor(mSpeed);                                
        leftMotor(mSpeed);                                 
        
      }
      else if (botDirection == "b")                   
      {
        rightMotor(-mSpeed);                               
        leftMotor(-mSpeed);                                
        
      }
      else if (botDirection == "r")                     
      {
        rightMotor(mSpeed);                               
        leftMotor(-mSpeed);                                 
        
      }
      else if (botDirection == "l")                 
      {
        rightMotor(-mSpeed);                               
        leftMotor(mSpeed);                               
        
      }
    }
  }
  else
  {
    rightMotor(0);                                  
    leftMotor(0);                                  
  }
}
/********************************************************************************/

void rightMotor(int motorSpeed)                       
{
  if (motorSpeed > 0)                                 
  {
    digitalWrite(AIN1, HIGH);                         
    digitalWrite(AIN2, LOW);                          
  }
  else if (motorSpeed < 0)                            
  {
    digitalWrite(AIN1, LOW);                          
    digitalWrite(AIN2, HIGH);                         
  }
  else                                                
  {
    digitalWrite(AIN1, LOW);                          
    digitalWrite(AIN2, LOW);                          
  }
  analogWrite(PWMA, abs(motorSpeed));                 
}

/********************************************************************************/
void leftMotor(int motorSpeed)                        
{
  if (motorSpeed > 0)                                 
  {
    digitalWrite(BIN1, HIGH);                         
    digitalWrite(BIN2, LOW);                         
  }
  else if (motorSpeed < 0)                            
  {
    digitalWrite(BIN1, LOW);                          
    digitalWrite(BIN2, HIGH);                         
  }
  else                                                
  {
    digitalWrite(BIN1, LOW);                         
    digitalWrite(BIN2, LOW);                          
  }
  analogWrite(PWMB, abs(motorSpeed));                 

                          
  }


```


## Results

### Part 1

Table 1 - Measured vs reported distances (measured from back of sensor)

| Reported by Program (cm) | Measured by ruler (cm) |
|:------------------------:|:------------------:|
|   2.97                   |  2.7               |
|   2.97                   |  3.0               |
|   3.62                   |  6.3               |
|   8.79                   |  9.7               |
|   12.47                  |  13.5              |

### Part 2

For the final circuit and code in part 2, a distance greater than 10cm from the sensor results in the motors running based on the given input (i.e. F 1 for a forward low speed). For a distance less than 10cm, the motors stop, which would allow the robot to stop before hitting an object in front of it. One thing to note is that this code will only effectively stop the motors when the obstacle is in front of the sensor, so if there is an obstacle behind the robot while it is going backward, the robot may still crash unless there is a back-facing sensor. Additionally, this particular code stops the motors from running in any direction when the obstacle is in front of the sensor, so the motors will stop running backwards even if the obstacle is in front.

## Discussion

### Part 1 - Learn to Listen
What is the resolution of this sensing system?
> This sensing system is not very precise. When the object was very close to the sensor, the measured distance was within a couple millimeters of the sensed distance, but as we moved the object farther away, the program became less accurate. This is shown in Table 1 above. 


### Part 2 - Move It

What is the minimum speed number for the motors to move forward? 
>The minimum speed setting for the motors was 30. We were surprised that this number was not "1". After looking into it, this could be due to a variety of factors. For example, when set to very low speeds the motor may not be capable of overcoming friction which will cause it to remain still. Another reason that the motor would not move could be that voltage drop across the H-bridge was too large, preventing electricity from reaching the motor. 

## Conclusion

This lab introduced us to three main components. The first component was the ultra sonic sensor, a device which utilizes echolocation to determine the distance of an object from the sensor. The second component was an actuator; in our case an actuator is described as a device capable of converting electrical energy into mechanical motion. The third component is an H-bridge; in this lab, a H-bridge was used to control the speed and direction of our motors. We also worked with the provided motors in the Sparkfun kit, the provided motors are brush motors.

The main take-aways in this lab include the use of an H-Bridge to control a brush motor, the use of sensors within a system, and integration of different  codes. Working more with code helped us become more familiar with C++, along with the problem solving steps necessary to fix broken code. The ability to change inputs within a system will be helpful for our final project because we intend to have the game start once a photoresistor has been covered with a "coin". Most importantly the use of brush motors should be applicable for our final project as a cheap way to control the claw in our claw machine. This will be necessary to move the claw back and forth.



