#include <Wire.h>
#include "MAX30105.h"          // Correct SparkFun library for MAX30102/MAX30105
#include <LiquidCrystal_I2C.h>

// Pin definitions
#define TCRT5000_PIN A0
#define BUZZER_PIN 12
#define LED_PIN 13

// Threshold for clot detection (calibrate this)
#define CLOT_THRESHOLD 500

// Finger detection threshold (calibrate with Serial Monitor)
#define FINGER_THRESHOLD 50000

// Sensor & LCD objects
MAX30105 particleSensor;
LiquidCrystal_I2C lcd(0x27, 16, 2);

void setup() {
  Serial.begin(9600);
  Serial.println("Starting Non Invasive Clot Detection Device...");

  pinMode(BUZZER_PIN, OUTPUT);
  pinMode(LED_PIN, OUTPUT);
  Wire.begin();

  // LCD
  lcd.init();
  lcd.backlight();
  lcd.print("Starting...");

  // MAX30102 init
  if (!particleSensor.begin(Wire)) {
    Serial.println("MAX30102 not found. Check wiring!");
    lcd.clear();
    lcd.print("Sensor ERROR!");
    while (1); // Halt
  }

  // Configure MAX30102
  byte powerLevel = 0x1F;
  byte sampleAverage = 4;
  byte ledMode = 2; // Red + IR
  int sampleRate = 400;
  int pulseWidth = 411;
  int adcRange = 4096;

  particleSensor.setup(powerLevel, sampleAverage, ledMode, sampleRate, pulseWidth, adcRange);

  lcd.clear();
  lcd.print("Sensor Ready");
  delay(1000);
}

void loop() {
  // Read MAX30102 values
  long irValue = particleSensor.getIR();
  long redValue = particleSensor.getRed();

  // Read clot sensor
  int tcrtValue = analogRead(TCRT5000_PIN);

  // Detect if finger is present
  bool fingerDetected = (irValue > FINGER_THRESHOLD);

  // Compute SpO2 (basic approximation, not medically accurate)
  float spO2 = 0;
  if (fingerDetected && irValue > 0) {
    float ratio = (float)redValue / (float)irValue;
    spO2 = 110 - (18.6 * ratio);  
  }

  // Detect clot only if finger present
  bool clotDetected = false;
  if (fingerDetected && (tcrtValue < CLOT_THRESHOLD)) {
    clotDetected = true;
  }

  // Update LCD
  lcd.clear();
  if (fingerDetected) {
    lcd.setCursor(0, 0);
    lcd.print("SpO2: ");
    lcd.print(spO2, 1);
    lcd.print("%");

    lcd.setCursor(0, 1);
    if (clotDetected) {
      lcd.print("CLOT DETECTED!");
      digitalWrite(LED_PIN, HIGH);
      digitalWrite(BUZZER_PIN, HIGH);
    } else {
      lcd.print("Status: Normal");
      digitalWrite(LED_PIN, LOW);
      digitalWrite(BUZZER_PIN, LOW);
    }
  } else {
    lcd.setCursor(0, 0);
    lcd.print("Place Finger...");
    digitalWrite(LED_PIN, LOW);
    digitalWrite(BUZZER_PIN, LOW);
  }

  // Debug
  Serial.print("IR: "); Serial.print(irValue);
  Serial.print(" | Red: "); Serial.print(redValue);
  Serial.print(" | SpO2: "); Serial.print(spO2);
  Serial.print("% | TCRT: "); Serial.print(tcrtValue);
  Serial.print(" | Finger: "); Serial.print(fingerDetected ? "YES" : "NO");
  Serial.print(" | Clot: "); Serial.println(clotDetected ? "YES" : "NO");

  delay(200);
}
