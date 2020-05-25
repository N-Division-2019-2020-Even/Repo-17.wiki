#include<Servo.h>

Servo myservo1;

Servo myservo2;

int pos1=0;

int pos2=0;


void setup()

{

Serial.begin(9600);

  myservo1.attach(7);

  myservo2.attach(2);

  myservo1.write(pos1);

  myservo2.write(pos2);

  pinMode(8,OUTPUT);

  pinMode(3,OUTPUT);

  
}

void loop()

{
  
  int pos1=0;

  myservo1.write(pos1);

  digitalWrite(8,HIGH);
  
  for(pos1=0; pos1<=180; pos1+=1)

  {

    digitalWrite(3,HIGH);

    myservo1.write(pos1);

    delay(10);

  }// Delay a little bit to improve simulation performance

  for(pos1=180; pos1>=0; pos1-=1)

{

   digitalWrite(3,HIGH);

   myservo1.write(pos1);

    delay(10);

  }

  delay(1000);

  
  for(pos2=0; pos2<=180; pos2+=1)

  {  

    digitalWrite(3,LOW);

    myservo2.write(pos2);

    delay(10);

  }// Delay a little bit to improve simulation performance

  for(pos2=180; pos2>=0; pos2-=1)

  {

    digitalWrite(3,LOW);

   myservo2.write(pos2);

    delay(10);

  }

 delay(1000);

}