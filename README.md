# sensor-api-dan-asap
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

LiquidCrystal_I2C lcd(0x27, 16, 2);


#define PIN_ASAP A0    
#define PIN_API A1     
#define PIN_BUZZER 8   


int batasAsap = 185;  
int batasApi = 110;    

void setup() {
  Serial.begin(9600);
  
  pinMode(PIN_ASAP, INPUT);
  pinMode(PIN_API, INPUT);
  pinMode(PIN_BUZZER, OUTPUT);

  lcd.init();
  lcd.backlight();

  lcd.setCursor(0, 0);
  lcd.print("SISTEM DETEKSI");
  lcd.setCursor(0, 1);
  lcd.print("ASAP & API AKTIF");
  delay(2000);
  lcd.clear();
}

void loop() {
  int nilaiAsap = analogRead(PIN_ASAP);
  int nilaiApi = analogRead(PIN_API); 

  Serial.print("Asap: ");
  Serial.print(nilaiAsap);
  Serial.print(" | Nilai Api (A1): ");
  Serial.println(nilaiApi);

  
  bool adaApi = (nilaiApi < batasApi); 
  bool adaAsap = (nilaiAsap > batasAsap);

  if (adaApi && adaAsap) {
    digitalWrite(PIN_BUZZER, HIGH);
    lcd.setCursor(0, 0);
    lcd.print("BAHAYA! API+ASAP");
    lcd.setCursor(0, 1);
    lcd.print("Asap: ");
    lcd.print(nilaiAsap);
    lcd.print("     ");
  } 
  else if (adaApi) {
    digitalWrite(PIN_BUZZER, HIGH);
    lcd.setCursor(0, 0);
    lcd.print("PERINGATAN!     ");
    lcd.setCursor(0, 1);
    lcd.print("API TERDETEKSI! ");
  } 
  else if (adaAsap) {
    digitalWrite(PIN_BUZZER, HIGH);
    lcd.setCursor(0, 0);
    lcd.print("AWAS ADA ASAP!  ");
    lcd.setCursor(0, 1);
    lcd.print("Kadar: ");
    lcd.print(nilaiAsap);
    lcd.print("     ");
  } 
  else {
    digitalWrite(PIN_BUZZER, LOW);
    lcd.setCursor(0, 0);
    lcd.print("KONDISI AMAN    ");
    lcd.setCursor(0, 1);
    lcd.print("Asap: ");
    lcd.print(nilaiAsap);
    lcd.print("     ");
  }

  delay(300);
}
