#include <Arduino.h>

#include "DCMDriverL298.h"


{
	pinMode(m_pinA1,OUTPUT);

    pinMode(m_pinA2,OUTPUT);

    pinMode(m_pinB1,OUTPUT);

    pinMode(m_pinB2,OUTPUT);

    pinMode(m_enA,OUTPUT);

    pinMode(m_enB,OUTPUT);
    
 	stopMotors();
}


void 

DCMDriverL298::setMotorA(int speed, bool dir)

{
	
setMotor(m_enA, m_pinA1, m_pinA2, speed, dir);

}


void

DCMDriverL298::setMotorB(int speed, bool dir)

{

	setMotor(m_enB, m_pinB1, m_pinB2, speed, dir);

}

void DCMDriverL298::stopMotorA()

{

	off(m_enA, m_pinA1, m_pinA2);

}


void DCMDriverL298::stopMotorB()

{

	off(m_enB,m_pinB1,m_pinB2);

}


void DCMDriverL298::stopMotors()


{
	stopMotorA();
	stopMotorB();

}


void DCMDriverL298::setMotor(int pinPWM, int pinDir1, int pinDir2, int speed, bool dir)

{

	analogWrite(pinPWM,speed);
	
        digitalWrite(pinDir1,!dir);
	
        digitalWrite(pinDir2,dir);


}



void DCMDriverL298::off(int pinPWM, int pinDir1, int pinDir2)

{

analogWrite(pinPWM, 0);

digitalWrite(pinDir1,LOW);

digitalWrite(pinDir2,LOW);

}


#include <Servo.h> //including library for servo motor//

Servo servo1;

Servo servo2;

int p; //defining angular position of servo motor 1//

int q; //defining angular position of servo motor 2//

void rotate(int counter);

void setup()

{

pinMode(clk,INPUT);

pinMode(dt,INPUT);

pinMode(sw,INPUT);

pinMode(motor_p1,OUTPUT); 

pinMode(motor_p2,OUTPUT);

servo1.attach(7);

servo2.attach(8);

Serial.begin(9600);

laststate=digitalRead(clk); 

}

void loop()

{

state=digitalRead(clk); 

if(state!=laststate) 

{

if(digitalRead(dt)!=state) 

{

counter++;              
}

else

{

counter--;              
}