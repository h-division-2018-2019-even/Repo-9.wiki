# Name of the subsystem:Movement and Digging

# Fabrication Details:
## Base:
For the base of the bot we have selected acrylic sheet as it is light weight and stronger.it is also sustainable and can withstand the weight up to good level i.e it ca handle the weight of heavy components.As it is light weight it does not disturb the function of the bot in any manner.And it is supported by the metal channels.For the movement of the bot we have used 2 DC motor of 60 rpm connected to 2 wheels and 2 dummy shafts connected to other 2 wheels.

In case of digging of the soil we have used 3 allumininum L clamps. The 3 alluminium L clamps are attached to the bot by the L channel. Firstly the L channel is attached to the bot by the help of nuts and bolts and on that L channel we have attached 3 L clamps.The reason to use L clamps for digging is that they are tough so they can dig the soil easily and are sharp at the tip.
And we are connecting with 2 channel relay and integrating it with Arduino mega 2560 for movement.

#Interaction details:
*  Material Interaction:Components and Base structure Acrylic sheet, Arduino Mega 2560,2 channel relay(2),2 DC motors(60 rpm), jumper wires for connection,bread board, Bluetooth module, L channel,L clamps(3).
* Data interaction:Program uploaded on Arduino IDE and app created using MIT Inventor app through which commands can be given to move forward,backward,left,right and stop.The Program from Arduino IDE sent to Arduino Mega 2560 with the help of MIT app signals are sent to Bluetooth .From Bluetooth the instruction are sent to Arduino Mega 2560 then Arduino Mega 2560 runs the program as per the need of the user.
* Energy interaction:12 V battery gives the power supply to the motors, and 5V supply from laptop/adapter/power bank is given to Arduino.
The bot can be stopped at any point as we can control the movement of the bot through the app.

## photo of subsystem
![](https://user-images.githubusercontent.com/46964279/56867423-dd95b700-6999-11e9-881e-dcb22787225d.jpg)




void setup()

{

  pinMode(6,OUTPUT);//RIGHT

  pinMode(7,OUTPUT);

  pinMode(8 ,OUTPUT);//LEFT

  pinMode(9,OUTPUT);

  
  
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

