
#include <ESP32Servo.h>

Servo myServo;

// Pin definitions
const int metalPin = 27;   // Metal detector signal pin
const int servoPin = 14;   // Servo signal pin

void setup() {
  pinMode(metalPin, INPUT);   // Metal detector as input

  myServo.attach(servoPin);
  myServo.write(0);           // Initial position: 0 degree

  Serial.begin(9600);
}

void loop() {
  int metalState = digitalRead(metalPin);

  if (metalState == HIGH) {   // Metal detected
    myServo.write(90);
    Serial.println("Metal Detected → Servo at 90°");
  } else {                    // No metal
    myServo.write(0);
    Serial.println("No Metal → Servo at 0°");
  }

  delay(200);  // Small delay for stability
}