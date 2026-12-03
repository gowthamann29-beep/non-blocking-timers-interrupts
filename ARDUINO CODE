# non-blocking-timers-interrupts
// Pin Definitions
const int SENSOR_PIN = A0;       // Potentiometer or analog sensor
const int STATUS_LED_PIN = 13;   // Task B: Heartbeat LED (blinks every 1000 ms)
const int ALERT_LED_PIN = 8;     // Interrupt-controlled LED
const int BUTTON_PIN = 2;        // External Interrupt Pin (INT0 on Arduino Uno)

// Timing Intervals (in milliseconds)
const unsigned long TASK_A_INTERVAL = 250;   // Fast task: Read sensor every 250 ms
const unsigned long TASK_B_INTERVAL = 1000;  // Slow task: Toggle LED every 1000 ms

// State & Timer Variables
unsigned long prevMillisA = 0;
unsigned long prevMillisB = 0;
bool statusLedState = LOW;

// Volatile variables for Interrupt Service Routine (ISR)
volatile bool alertLedState = LOW;
volatile unsigned long lastInterruptTime = 0;

// Interrupt Service Routine (ISR) - runs immediately on button press
void handleButtonInterrupt() {
  unsigned long interruptTime = millis();
  // Software debounce (ignore triggers within 200 ms)
  if (interruptTime - lastInterruptTime > 200) {
    alertLedState = !alertLedState;
    digitalWrite(ALERT_LED_PIN, alertLedState);
    lastInterruptTime = interruptTime;
  }
}

void setup() {
  Serial.begin(9600);

  pinMode(STATUS_LED_PIN, OUTPUT);
  pinMode(ALERT_LED_PIN, OUTPUT);
  pinMode(BUTTON_PIN, INPUT_PULLUP); // Active-LOW push button

  // Attach hardware interrupt on FALLING edge (button press)
  attachInterrupt(digitalPinToInterrupt(BUTTON_PIN), handleButtonInterrupt, FALLING);

  Serial.println("Non-Blocking Scheduler Initialized.");
}

void loop() {
  unsigned long currentMillis = millis();

  // --- TASK A: Fast Sensor Read (every 250 ms) ---
  if (currentMillis - prevMillisA >= TASK_A_INTERVAL) {
    prevMillisA = currentMillis;

    int sensorValue = analogRead(SENSOR_PIN);
    Serial.print("[Task A - 250ms] Sensor Value: ");
    Serial.println(sensorValue);
  }

  // --- TASK B: Slow Heartbeat LED Blink (every 1000 ms) ---
  if (currentMillis - prevMillisB >= TASK_B_INTERVAL) {
    prevMillisB = currentMillis;

    statusLedState = !statusLedState;
    digitalWrite(STATUS_LED_PIN, statusLedState);
    Serial.println("[Task B - 1000ms] Status LED Toggled");
  }
}

## Circuit Wiring
(For Wokwi / Tinkercad / Hardware)ComponentArduino Uno PinNotesPotentiometerA0 (SIG), 5V (VCC), GNDSimulates analog sensor inputStatus LED (Green)Pin 13 (via 220Ω resistor) & GNDControlled by Task B (1000 ms)Alert LED (Red)Pin 8 (via 220Ω resistor) & GNDToggled instantly by InterruptPush ButtonPin 2 and GNDUses internal pull-up (INPUT_PULLUP)
