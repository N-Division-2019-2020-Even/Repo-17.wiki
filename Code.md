#include<Servo.h>

Servo myservo;

int position=0;

int pin=3;

  
void setup()

{
Serial.begin(9600);

  myservo.attach(7);

  myservo.write(position);

  pinMode(8,OUTPUT);

    pinMode(3,OUTPUT);
  
}

void loop()

{

  int pos=0;

  myservo.write(pos);

  digitalWrite(8,HIGH);

  digitalWrite(3,HIGH);

  for(position=0; position<=180; position+=1)

    myservo.write(position);

    delay(10); // Delay a little bit to improve simulation performance

  for(position=180; position>=0; position -=1)

  {

   myservo.write(position);

    delay(10);

  }

}