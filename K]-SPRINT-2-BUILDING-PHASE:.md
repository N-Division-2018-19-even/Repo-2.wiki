# SPRINT 2
## Subsystem name:Sensing Unit
## Fabrication Plan
Sensing unit consists of  conveyor belt,IR sensors and  webcam.
## Interaction Aspect Details

The objects which are sent from subsystem1 are further carried by conveyor belt.When the objects fall on the conveyor belt the IR Sensor will detect the object and the conveyor belt  start rotating and further the object will be sensed by the webcam.Further when it moves another IR Sensor will detect the sensed object and the conveyor belt stops rotating and then the sensed object will be sent to another subsystem.

***

## Program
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


***

## Subsystem 2:

![spr2](https://user-images.githubusercontent.com/46932755/57321651-6f7e8c00-711f-11e9-983a-2c599a73d69a.jpg)
![sprint 2](https://user-images.githubusercontent.com/46932755/57321653-70172280-711f-11e9-99eb-5d75ff9ad979.jpg)
![srrnt 2](https://user-images.githubusercontent.com/46932755/57321725-92a93b80-711f-11e9-9512-0b942a4c4265.jpg)
