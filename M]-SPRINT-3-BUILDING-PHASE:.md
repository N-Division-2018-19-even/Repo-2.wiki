# SPRINT 3
## Subsystem Name:Dispensing Unit
## Fabrication plan
Dispensing unit consist of a  container made up of a foam sheet.

## Interaction Aspect Details 
Based on the colour, shape, size of the objects sensed by the webcam in subsystem2 the dispenser will rotate with the help of servo  motor.

## Program
#include<servo.h>

Servo myservo;


int ir_1 = 8;

int ir_2 = 28;

int ard_op = 53;

int ard_ip = 52;

void setup()

{ 

  //Arduino 1(all devices)

  pinMode(52,INPUT);

  pinMode(53,OUTPUT);


  //dc  02


  pinMode(26,OUTPUT);

  pinMode(27,OUTPUT);

  //IR  02

  pinMode(28,INPUT);

}


void loop() 

{

  if(digitalRead(ir_2) == LOW)

  {

    dc_02_off();

    digitalWrite(ard_op,HIGH);

    delay(3000);

    if(digitalRead(ard_ip) == 1)

    {

      if(myservo.read() != 10)

      {

        servo_rotate();

        for(x = 55; x>=10 ; x -= 1)

        {

          myservo.write(x);

          delay(50);

        }

      }

    }

    else

    {

      if(myservo.read() != 100)

      {

        servo_rotate();

        for(x = 55; x<=100 ; x += 1)

        {

          myservo.write(x);

          delay(50);

        }

      }

    }

    

    dc_02_on();

  }

  else

  {

    dc_02_on();

  }

}



//Funtionalities



void dc_02_on()

{

  digitalWrite(26,HIGH);

  digitalWrite(27,LOW);


  delay (3000);

}




void dc_02_off()

{

  digitalWrite(26,LOW);

  digitalWrite(27,LOW);

  delay (1000);

}


void servo_rotate()

{

 int x;

 x = myservo.read();

 Serial.println(x); 



 if(x == 10)


 {

  for(x = 10; x<=55 ; x+=1)

  {

    myservo.write(x);

    delay(50);

  }

 }

 if(x == 100)

 {

  for(x = 100; x>=55 ;x-=1)

  {


    myservo.write(x);

    delay(50); 

  }

 }



 else

 {

  myservo.write(55);

  myservo.write(55);

 }

}

## Subsystem 3:


![sprnt 3](https://user-images.githubusercontent.com/46932755/57321757-a5bc0b80-711f-11e9-9f58-47e24d7fb778.jpg)
![sprint3](https://user-images.githubusercontent.com/46932755/57321772-a9e82900-711f-11e9-83ca-fc27ee96fdd4.jpg)




