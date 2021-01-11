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
- nodeMCU FSR + Speaker
```c
int led = 16;       // Pin D0 
int rec = 13;       // Pin D7
int playe = 14;     // Pin D5
int sensorOut = A0; // Pin A0

int pressure=0; 

void setup(){
  
  pinMode(led, OUTPUT);
  pinMode(rec, INPUT);
  pinMode(playe, OUTPUT);    
  Serial.begin(9600);
  Serial.println("******command******");
  Serial.println("1. record 10sec");
  Serial.println("2. play");    
}

void loop(){
  
  pressure = analogRead(sensorOut);         
  Serial.println(pressure);                 
  pressure = map(pressure, 0, 1023, 0, 255);
  analogWrite(led, pressure);               
  delay(100);

  if(pressure > 10){
    Serial.println("Play the record");
    digitalWrite(playe,HIGH);
    delay(10);
    digitalWrite(playe, LOW);
  }
}
```