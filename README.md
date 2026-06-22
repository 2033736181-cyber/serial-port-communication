# serial-port-communication
#include <Arduino.h>

const int LED1_PIN = 2;
const int LED2_PIN = 4;

bool led1State = LOW;
bool led2State = LOW;

void setup() {
  Serial.begin(115200);
  while (!Serial) delay(10);

  pinMode(LED1_PIN, OUTPUT);
  pinMode(LED2_PIN, OUTPUT);

  digitalWrite(LED1_PIN, led1State);
  digitalWrite(LED2_PIN, led2State);

  Serial.println("指令：");
  Serial.println("  '1' - 控制 LED1 亮/灭");
  Serial.println("  '2' - 控制 LED2 亮/灭");
}

void loop() {
  if (Serial.available() > 0) {
    String command = Serial.readStringUntil('\n');
    command.trim();

    if (command == "1") {
      led1State = !led1State;
      digitalWrite(LED1_PIN, led1State ? HIGH : LOW);
      Serial.println(led1State ? "LED1亮" : "LED1灭");
    } 
    else if (command == "2") {
      led2State = !led2State;
      digitalWrite(LED2_PIN, led2State ? HIGH : LOW);
      Serial.println(led2State ? "LED2亮" : "LED2灭");
    } 
    else if (command.length() > 0) {
      Serial.print("无效指令：");
      Serial.println(command);
    }
  }
}
