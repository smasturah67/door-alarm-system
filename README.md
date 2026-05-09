//security-alert-system
// Motion detection alarm system using, ESP32 HC-SR04 ultrasonic sensor with siren 12V 
#include <WiFi.h>
#include <WiFiClientSecure.h>
#include <UniversalTelegramBot.h>
#include "time.h"

const char* ssid = "estevao";
const char* password = "pass";

#define BOTtoken "**********************************"
#define CHAT_ID "*********"

WiFiClientSecure client;
UniversalTelegramBot bot(BOTtoken, client);

const char* ntpServer = "pool.ntp.org";
const long gmtOffset_sec = 8 * 3600;

#define TRIG_PIN 22
#define ECHO_PIN 23
#define LED_PIN 4
#define RELAY_PIN 19

#define DIST_THRESHOLD 90

bool armed = false;
bool alarmActive = false;

long duration;
float distance;

unsigned long lastAlertTime = 0;
unsigned long lastBotCheck = 0;
unsigned long alarmStart = 0;

void connectWiFi() {
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(300);
  }
}

float readDistance() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);

  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  duration = pulseIn(ECHO_PIN, HIGH, 30000);

  if (duration == 0) return -1;

  float d = duration * 0.034 / 2;

  if (d <= 0 || d > 400) return -1;

  return d;
}

void handleNewMessages(int numNewMessages) {
  for (int i = 0; i < numNewMessages; i++) {

    String text = bot.messages[i].text;
    String chat_id = bot.messages[i].chat_id;

    if (chat_id != CHAT_ID) continue;

    text.toLowerCase();

    if (text == "arm") {
      armed = true;
      digitalWrite(LED_PIN, HIGH);
      bot.sendMessage(CHAT_ID, "SYSTEM ARMED", "");
    }

    if (text == "disarm") {
      armed = false;
      alarmActive = false;
      digitalWrite(LED_PIN, LOW);
      digitalWrite(RELAY_PIN, LOW);
      bot.sendMessage(CHAT_ID, "SYSTEM DISARMED", "");
    }

    if (text == "status") {
      String msg = "SYSTEM: ";
      msg += (armed ? "ARMED" : "DISARMED");
      bot.sendMessage(CHAT_ID, msg, "");
    }
  }
}

void setup() {

  Serial.begin(115200);

  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  pinMode(LED_PIN, OUTPUT);
  pinMode(RELAY_PIN, OUTPUT);

  digitalWrite(LED_PIN, LOW);
  digitalWrite(RELAY_PIN, LOW);

  client.setInsecure();

  connectWiFi();

  configTime(gmtOffset_sec, 0, ntpServer);

  bot.sendMessage(CHAT_ID, "SYSTEM READY", "");
}

void loop() {

  if (millis() - lastBotCheck > 1500) {
    int numNewMessages = bot.getUpdates(bot.last_message_received + 1);

    while (numNewMessages) {
      handleNewMessages(numNewMessages);
      numNewMessages = bot.getUpdates(bot.last_message_received + 1);
    }

    lastBotCheck = millis();
  }

  if (armed) {

    distance = readDistance();

    bool motionNow = (distance > 0 && distance < DIST_THRESHOLD);

    if (motionNow && !alarmActive &&
        millis() - lastAlertTime > 10000) {

      struct tm timeinfo;
      char timeStr[20] = "--:--:--";
      if (getLocalTime(&timeinfo)) {
        strftime(timeStr, sizeof(timeStr), "%H:%M:%S", &timeinfo);
      }

      Serial.print("MOTION | TIME: ");
      Serial.print(timeStr);
      Serial.print(" | DIST: ");
      Serial.println(distance);

      digitalWrite(RELAY_PIN, HIGH);

      alarmStart = millis();
      alarmActive = true;

      String msg = "WARNING\n";
      msg += "MOTION DETECTED\n";
      msg += "DISTANCE: " + String(distance) + " CM\n";
      msg += "TIME: " + String(timeStr) + "\n";
      msg += "STATUS: ARMED";

      bot.sendMessage(CHAT_ID, msg, "");

      lastAlertTime = millis();
    }

    if (alarmActive) {
      if (millis() - alarmStart > 1000) {
        digitalWrite(RELAY_PIN, LOW);
        alarmActive = false;
      }
    }
  }
}

