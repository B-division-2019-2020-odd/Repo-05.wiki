

# ****Sub System-****

 Notification


# ****Fabrication plan-****


Use of relay ,LED and Arduino

# ****Interaction aspect Details-****


Data interaction-

Controlling LED using Arduino relay module . Connect the 5V and the ground of the Arduino with the 5V and the ground of the relay module. Then connect the signal pin of the relay module with the pin 12 of the Arduino.
Connect the pin 13 of Arduino to the common of relay module and the normally open (NO) of the relay module to the positive pin of the LED. Connect the other pin of LED to the ground of Arduino.

# ****Program-****

 void setup()
{
pinMode(1, OUTPUT);
pinMode(2,OUTPUT);
}

void loop()
{
digitalWrite(1,HIGH);
digitalWrite(2,LOW);
delay(1000);
digitalWrite(1,HIGH);
digitalWrite(1,HIGH);
delay(1000);
}

# ***Sub system photo***
![](https://github.com/B-division-2019-2020-odd/Repo-05/blob/master/IMG-20191125-WA0008.jpg)


# Functionality Test Plan

|Funcions|planned inputs|test procedure|
