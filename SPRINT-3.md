# Name of the subsystem:Obstacle detection,Covering

# Fabrication details:
A sheet metal is used for the covering of the soil. 2 holes are drilled on the metal sheet so that it can be fixed to the back of the bot with the help of the nuts and bolts.
for the obstacle detection ultrasonic sensor is fixed at the front of the bot .

# Interaction details:
* Material interaction:The components are metal sheet coverer,ultra sonic sensor connected to Arduino mega 2560.
The material interaction in case of covering is that the sheet metal is interacted with the soil by covering it.
* Data interaction:The coverer needs no data involvement.But for the obstacle detection data is provided to the ultrasonic sensor from the code in Arduino IDE and commands of MIT Inventor app.
From these two inputs it stops whenever it comes across any obstacle.
* Energy interaction:so with the help of 12 V battery power is supplied to two 60 rpm DC motors and 9V supply from battery is given to Arduino.

##photo of subsystem:
![](https://user-images.githubusercontent.com/46964279/56867486-9825b980-699a-11e9-9f1e-c2305cee1b6f.jpg)


int trigpin=11;
int echopin=12;

void setup()

{

  pinMode(6,OUTPUT);//RIGHT

  pinMode(7,OUTPUT);

  pinMode(8 ,OUTPUT);//LEFT

  pinMode(9,OUTPUT);

  pinMode(2,OUTPUT);// Rotar

  pinMode(3,OUTPUT);
  
  pinMode(trigpin,OUTPUT);

  pinMode(echopin,INPUT);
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
float getdistance() 
{
  float duration,distance;
  digitalWrite(trigpin,LOW);
  delayMicroseconds(2);

  digitalWrite(trigpin,HIGH);
  delayMicroseconds(8);
  digitalWrite(trigpin,LOW);

  duration=pulseIn(echopin,HIGH);
  distance=duration*0.017;
 return distance;
}
