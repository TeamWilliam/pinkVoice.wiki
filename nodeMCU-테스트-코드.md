- nodeMCU FSR 센서
```c
int led = 16;       // Pin D0 
int sensorOut = A0; // Pin A0 

int pressure; 

void setup(){
  
  pinMode(led, OUTPUT);     
  Serial.begin(9600);       

}

void loop(){
  
  pressure = analogRead(sensorOut);         
  Serial.println(pressure);                 
  pressure = map(pressure, 0, 1023, 0, 255);
  analogWrite(led, pressure);               
  delay(100);                               
}
```