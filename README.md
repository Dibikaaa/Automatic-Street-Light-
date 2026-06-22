
# Automatic Street Light using Arduino Uno

This project turns an LED ON automatically when it gets dark and OFF when it’s bright. Uses LDR as light sensor. Built and tested on Tinkercad.

### **Circuit**
![Tinkercad Circuit](circuit.png)

### **Components**
1. Arduino Uno R3
2. LDR - Light Dependent Resistor
3. LED
4. 220Ω Resistor - for LED current limiting
5. 10kΩ Resistor - voltage divider for LDR
6. Jumper wires

### **Connections**
| Arduino Pin | Connected To |
| --- | --- |
| D11 | LED +ve via 220Ω resistor |
| GND | LED -ve |
| A0 | LDR junction |
| 5V | LDR via 10kΩ resistor |
| GND | LDR other end |

### **Code**
```cpp
// Automatic Street Light
int ldrPin = A0;    // LDR connected to A0
int ledPin = 11;    // LED connected to D11
int lightLevel;     

void setup() {
  pinMode(ledPin, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  lightLevel = analogRead(ldrPin);  // Read LDR value 0-1023
  Serial.println(lightLevel);       // For debugging
  
  if (lightLevel < 500) {           // Adjust threshold as needed
    digitalWrite(ledPin, HIGH);     // Dark - LED ON
  } 
  else {
    digitalWrite(ledPin, LOW);      // Bright - LED OFF
  }
  delay(100);
}
#Tinkercad circuit link
https://www.tinkercad.com/things/566O5RPISUY-automatic-street-light-/editel?returnTo=https%3A%2F%2Fwww.tinkercad.com%2Fdashboard&sharecode=bphOODQmGdv7_mef8cKITmwMzZauXPFqpegPONo4HRk
