INTERACTION BETWEEN AURDINO AND BLUETOOTH
# SUB SYSTEM
USER INPUT
# INTERACTION ASPECT
DETAILS-
Data interaction-user given data is sent and recieved between bluetooth module ans microcontroller
# PROGRAM
void setup() {
Serial.begin(9600);
pinMode(13,OUTPUT);  // put your setup code here, to run once:

}

void loop() {
 char data;
 data=Serial.read();
 if (data=='1')
 digitalWrite(13,HIGH);
 else (data=='o');
 digitalWrite(13,LOW);// put your main code here, to run repeatedly:

}
# SUB SYSTEM PHOTO
# FUNCTIONALITY TEST PLAN
Functions Planned inputs Test Procedure
bluetooth run dc motor    using serial.begin and if else cases in program
