# Name of the subsystem:Sowing and Storage

# Fabrication Details:
For the storage of the seeds we have used square shaped container made up of foam sheet.And a rod is attached in the container which contains 3 rotating wheels. The 3 wheels are made up of acrylic sheet and they are rotated with the help of 1 DC motor. The container is attached to the base i.e acrylic sheet. We have made another container using foam sheet for the storing of components. In the base in front of the seed sowing container there is little space for the dropping of seeds.And a rectangle shaped foam sheet is kept or attached in the container and kept slant for the easy flow of seeds.

#Interaction Details:
* Material Interaction:Seed are stored in the containers and the materials which are interacting are Dc motors and a 2 channel relay. Components like bread board,2 channel relay,DC motor,jumper wires.
* Data Interaction:Program uploaded in Arduino IDE and commands provided in MIT inventor app.
The rod in the seed sowing container is rotated as we give the command to start the DC motor and then the wheels attached to the rod starts rotating,while rotating the carry the seeds as they have small slots and then the seeds fall down in the space provided in front of container on the bot.One seed is dropped at a time.So it interacts with Arduino mega 2560 and 2 channel relay.
* Energy interaction:so with the help of 12 V battery power is supplied to two 60 rpm DC motors and 9V supply from battery is given to Arduino.

##photo of subsystem:
![](https://user-images.githubusercontent.com/46964279/56867452-32d1c880-699a-11e9-8de6-3b32b3b1711f.jpg)



void setup()

{

  pinMode(6,OUTPUT);//RIGHT

  pinMode(7,OUTPUT);

  pinMode(8 ,OUTPUT);//LEFT

  pinMode(9,OUTPUT);

  pinMode(2,OUTPUT);// Rotar

  pinMode(3,OUTPUT);
  
 
  digitalWrite(2, HIGH);
  digitalWrite(3, HIGH);
  
  Serial.begin(9600);

}

 

void loop()

{
    char data=Serial.read();

  switch(data)

    {

      case '1': 
                if(getdistance()>20)
                backward();
                break;
      case '2':
              if(getdistance()>20)
              forward();
              break;
      case '3':
              if(getdistance()>20)
              right();
              break;
      case '4':
              if(getdistance()>20)
              left();
              break;
      case '5':
              nomoving();
              break;
      case '6':
              digitalWrite(2,HIGH);

     digitalWrite(3,LOW);
     break;

      case '7':
              digitalWrite(2,LOW);

     digitalWrite(3,LOW);
     break;

    }
}

void forward()

{
  Serial.print("MOVE FORWARD");
  digitalWrite(6,HIGH);//RIGHT

  digitalWrite(7,LOW);

  digitalWrite(8,LOW);//LEFT

  digitalWrite(9,HIGH);

  delay(500);

  digitalWrite(6,HIGH);

  digitalWrite(7,HIGH);

  digitalWrite(8,HIGH);

  digitalWrite(9,HIGH);

}

void backward()

{

  digitalWrite(6,LOW);//RIGHT

  digitalWrite(7,HIGH);

  digitalWrite(8,HIGH);//LEFT

  digitalWrite(9,LOW);

  delay(500);

  digitalWrite(6,HIGH);

  digitalWrite(7,HIGH);

  digitalWrite(8,HIGH);

  digitalWrite(9,HIGH);

}

void right()

{

  digitalWrite(6,HIGH);//RIGHT

  digitalWrite(7,HIGH);

  digitalWrite(8,HIGH);//LEFT

  digitalWrite(9,LOW);

  delay(500);

  digitalWrite(8,HIGH);

  digitalWrite(9,HIGH);

}

void left()

{

  digitalWrite(6,LOW);//RIGHT

  digitalWrite(7,HIGH);

  digitalWrite(8,HIGH);//LEFT

  digitalWrite(9,HIGH);

  delay(500);

  digitalWrite(6,HIGH);

  digitalWrite(7,HIGH);

}

void nomoving()
{
  digitalWrite(6,LOW);//RIGHT

  digitalWrite(7,LOW);

  digitalWrite(8,LOW);//LEFT

  digitalWrite(9,LOW);
}SS
void rotar()
{
     digitalWrite(2,HIGH);

     digitalWrite(3,LOW);
}

void stoprotar()
{
     digitalWrite(2,LOW);

     digitalWrite(3,LOW);
}

