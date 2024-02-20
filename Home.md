# Lab 6 Report - Moving with Purpose: Sensing and Mobility *****Incomplete***

Group members:
* Anastasia Myers
* Lauren Shackleford
* Rebecca Stacy

Date: 2/22/2024

## Summary

The purpose of this lab was to introduce ultrasonic sensors, and the use of H-bridges to control motors. In this lab, we also worked with Arduino IDE to explore and operate these new components. The goal of this lab was to integrate the ultrasonic sensor and motors to create a mobile "robot" that would be capable of sensing obstacles and preventing collision. To begin, we created a working sensor that was capable of reporting how far away an object was from our robot. Followed by the attachment of wheels and creation of code which allowed the robot to move on command. The code for movement needed to provide the robot a direction and a speed. After this, the code was altered to include the ultrasonic sensor and make the robot stop if within 10 cm of an obstacle. The use of brush motors should be applicable for our final project as a cheap way to control the claw in our claw machine, especially being able to work with direction.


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
1. Build the circuit below:

![image](https://github.com/laurshack/BAE305-SP24-Lab6/assets/156240511/89fdc755-e06f-41cb-9e2e-fa860e47c16a)


2. Write a program to control the movement of the motors.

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
  pinMode(switchPin, INPUT_PULLUP);   //set this as a pullup to sense whether the switch is flipped

  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  Serial.begin(9600);           //begin serial communication with the computer

  //prompt the user to enter a command
  Serial.println("Enter a direction followed by a distance.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left");
  Serial.println("Example command: f 50");
}

/********************************************************************************/
void loop()
{
  if (digitalRead(7) == LOW)
  {                                                     //if the switch is in the ON position
    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
    {
      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
      distance = Serial.readStringUntil(' ');           //read the characters in the command until you reach the second space

      //print the command that was just received in the serial monitor
      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(distance.toInt());

      if (botDirection == "f")                         //if the entered direction is forward
      {
        rightMotor(200);                                //drive the right wheel forward
        leftMotor(200);                                 //drive the left wheel forward
        delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "b")                    //if the entered direction is backward
      {
        rightMotor(-200);                               //drive the right wheel forward
        leftMotor(-200);                                //drive the left wheel forward
        delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "r")                     //if the entered direction is right
      {
        rightMotor(-200);                               //drive the right wheel forward
        leftMotor(255);                                 //drive the left wheel forward
        delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "l")                   //if the entered direction is left
      {
        rightMotor(255);                                //drive the right wheel forward
        leftMotor(-200);                                //drive the left wheel forward
        delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
    }
  }
  else
  {
    rightMotor(0);                                  //turn the right motor off
    leftMotor(0);                                   //turn the left motor off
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

  pinMode(trigPin, OUTPUT);  
	pinMode(echoPin, INPUT);  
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


