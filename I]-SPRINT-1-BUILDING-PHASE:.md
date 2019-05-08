# SPRINT 1
## Subsystem Name: Storing Unit

## Fabrication Plan
Storing unit consists of a container and rotating disc. Container and rotating disc are made up of a sheet metal. Disc is rotated with the help of a dc motor.

## Interaction Aspect Details
Initially the objects to be sorted  are dumped in the container  and then the programmed dc motor is switched on so that the disc rotates and the objects starts moving around.While moving the objects are sent to  further subsystem through the hole made to the container.

***

## Program

int ir_1 = 8;

int ir_2 = 28;

void setup()

{

  //dc  01

  pinMode(6,OUTPUT);

  pinMode(7,OUTPUT);

  //IR  01

  pinMode(8,INPUT);

}


void loop() 

{

  int x,y;


  x = digitalRead(ir_1);

  y = digitalRead(ir_2);

  if( digitalRead(ir_1)== LOW || digitalRead(ir_2) == LOW)


  {
    dc_01_off();
  }

  else

  {
    dc_01_on();
  }

}


void dc_01_on()

{

  digitalWrite(6,HIGH);

  digitalWrite(7,LOW);

  delay (500);

}


void dc_01_off()

{

  digitalWrite(6,LOW);

  digitalWrite(7,LOW);

  delay (500);


}


***

## Subsystem 1:

![sprnt 1](https://user-images.githubusercontent.com/46932755/57321371-d0599480-711e-11e9-9d0b-d03e9bdb2651.jpg)
![sprint 1](https://user-images.githubusercontent.com/46932755/57321390-db142980-711e-11e9-8913-50795cd70348.jpg)
