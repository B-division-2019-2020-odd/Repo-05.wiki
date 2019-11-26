

# ****Sub System-****

 Notification


# ****Fabrication plan-****


Use of relay ,LED and Arduino

# ****Interaction aspect Details-****


Data interaction-

Controlling LED using Arduino relay module .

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

Functions	Planned Inputs	Test procedure	Expected Output	Pass/Fail




MIT App Inventor	



Create an app  	
Test the app through Bluetooth which is connected to HC05	
Movement of the wiper stops when the button is pressed

 


	



Pass





LED blinking	 

Blinking of LED light by  connecting relay to the Arduino	



Program is uploaded in Arduino 	

Indication of completion	



Pass


