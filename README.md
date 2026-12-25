# Open-Loop DC Motor Speed Control with PWM

A DC motor driven from an Arduino UNO with no speed sensor and no feedback. Duty cycle goes up in steps and comes back down, and the motor speed follows it. It is the baseline that every closed-loop controller afterwards gets compared against.

## How it works

Pin 9 puts out a PWM signal into a motor driver. The driver switches the motor's own supply, and the Arduino shares a ground with it. A sketch sweeps the duty cycle from 0 to 255 in steps of 5, then back down, with 100 ms at each step.

```cpp
int motorPin = 9;

void setup() {
  Serial.begin(9600);
  pinMode(motorPin, OUTPUT);
}

void loop() {
  for (int duty = 0; duty <= 255; duty += 5) {
    analogWrite(motorPin, duty);
    delay(100);
  }
  for (int duty = 255; duty >= 0; duty -= 5) {
    analogWrite(motorPin, duty);
    delay(100);
  }
}
```

## What it showed

- Speed rises smoothly with duty cycle.
- Nothing checks the result, so the same duty cycle gives a different speed once the load or supply voltage changes. That is the argument for feedback.

## Hardware

Arduino UNO R3, an L298N or L293D motor driver, a DC motor, and a 6 to 12 V external supply.

## Demonstration

[Experiment video](https://drive.google.com/file/d/1_HNUQRvHHsRmJ2bg3dkZINVON3sQ3xko/view?usp=sharing)

## Author

Vamshikrishna Gadde, Arizona State University. [GitHub](https://github.com/GVK-Engine)
