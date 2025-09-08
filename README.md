# IOT_sensor_command
Arduino project  Temperature,  Light & Distance sensor with Serial commands

1) Components to add (search bar)

Arduino Uno R3

Breadboard
TMP36 
Photoresistor 
10 kΩ resistor
Ultrasonic Sensor HC-SR04

Jumper wires


> NOTE: We will use Serial Monitor (built-in) as the Virtual Terminal / Bluetooth substitute.



3) Wiring (exact)

Make common power rails: connect Arduino 5V → breadboard + rail, Arduino GND → breadboard − rail.

TMP36 (temperature)

TMP36 left pin → 5V

TMP36 middle (Vout) → A1 on Arduino

TMP36 right → GND

LDR (light sensor) — make voltage divider

LDR one leg → 5V

LDR other leg → A0 AND to one end of 10kΩ resistor

Other end of 10kΩ resistor → GND
(So A0 reads divider between LDR and 10k)


HC-SR04 (ultrasonic)

VCC → 5V

GND → GND

TRIG → D3

ECHO → D4


Also ensure Arduino GND is connected to breadboard GND (common ground).


4)  Arduino code 

// Tinkercad-friendly code: TMP36  + LDR + HC-SR04
#define LDR_PIN A0
#define TMP36_PIN A1
#define TRIG_PIN 3
#define ECHO_PIN 4

void setup() {
  Serial.begin(9600);
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  digitalWrite(TRIG_PIN, LOW);
  delay(50);
  Serial.println("READY - Commands: TEMP | LIGHT | DIST | ALL");
}

void loop() {
  if (Serial.available() > 0) {
    String cmd = Serial.readStringUntil('\n');
    cmd.trim();
    cmd.toUpperCase();

    if (cmd == "TEMP") Serial.println("TEMP:" + String(readTemp(), 2));
    else if (cmd == "LIGHT") Serial.println("LIGHT:" + String(readLight()));
    else if (cmd == "DIST") Serial.println("DIST:" + String(readDistance(), 2));
    else if (cmd == "ALL") Serial.println(allData());
    else Serial.println("ERR: UNKNOWN COMMAND");
  }
  // small non-blocking delay
  delay(50);
}

float readTemp() {
  int raw = analogRead(TMP36_PIN);
  float voltage = raw * (5.0 / 1023.0);
  float c = (voltage - 0.5) * 100.0; // TMP36: 0.5V = 0°C, 10mV per °C
  return c;
}

int readLight() {
  return analogRead(LDR_PIN); // 0..1023 (higher = more light depending on wiring)
}

float readDistance() {
  long duration;
  long sum = 0;
  const int samples = 3;
  for (int i = 0; i < samples; i++) {
    digitalWrite(TRIG_PIN, LOW);
    delayMicroseconds(2);
    digitalWrite(TRIG_PIN, HIGH);
    delayMicroseconds(10);
    digitalWrite(TRIG_PIN, LOW);
    duration = pulseIn(ECHO_PIN, HIGH, 30000); // timeout 30ms
    if (duration == 0) duration = 30000; // no echo -> treat as max
    sum += duration;
    delay(10);
  }
  float avg = sum / (float)samples;
  float distance_cm = (avg * 0.034) / 2.0;
  return distance_cm;
}

String allData() {
  String s = "";
  s += "TEMP:" + String(readTemp(),2);
  s += " LIGHT:" + String(readLight());
  s += " DIST:" + String(readDistance(),2);
  return s;
}

5) Simulation & Serial Monitor settings

1. Click Start Simulation.


2. Open Serial Monitor (bottom-right or the terminal icon).


3. Set Baud = 9600.


4. Set Line ending = Newline (so Arduino receives when you press Enter).


5. In Serial input box type commands exactly: TEMP LIGHT DIST ALL then press Enter.



Example outputs:

TEMP:27.45

LIGHT:512

DIST:23.40

TEMP:27.45 HUM:57 LIGHT:512 DIST:23.40





