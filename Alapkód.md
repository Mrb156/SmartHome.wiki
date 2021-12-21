

Az alábbi kódban inicializálásra kerülnek a szükséges alapkönyvtárak.
`#include "FirebaseESP8266.h"
#include <Adafruit_NeoPixel.h>
#include <ESP8266WiFi.h>
#include <DHT.h>`


Meghatározzuk a világításhoz szükséges paramétereket, továbbá, hogy melyik lábra érkezik adat.
` #define PIN       D2
 #define NUMPIXELS 8
 Adafruit_NeoPixel pixels(NUMPIXELS, PIN, NEO_GRB + NEO_KHZ800);`

Az alábbiakban meghatározzuk a radiátorhoz szükséges paramétereket, melyik lábra érkezik adat.
` #define PINH       D4
 #define NUMPIXELSH 8
 Adafruit_NeoPixel heat(NUMPIXELSH, PINH, NEO_GRB + NEO_KHZ800);`

Hőmérséklet mérő inicializálása:
`#define DHTPIN D3
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);`

Megadjuk a Wifire való csatlakozáshoz a szükséges SSID-t és Wifi jelszót:
`const char* ssid2 = "Vodafone-4DBE";
const char* password2 = "Cc5fvxrdsuEr";
const char* ssid = "Galaxy S10 MrB";
const char* password = "Morvai15";`

Az adatbázis elérését szolgáló objektum:
`FirebaseData firebaseData;`

Megadjuk a lámpa színéhez és fényerősségéhez tartozó értékeket:
`uint8_t redValue = 100;
uint8_t greenValue = 100;
uint8_t blueValue = 100;
uint8_t brightness = 50;
bool isAuto = false;
bool LEDisOn = true;`

A fényérzékelő attribútumai:

`const int sensorPin = A0;
int sensorMin = 1023; 
int sensorMax = 0; 
int sensorValue = 0;`

Biztonsági rendszer változói:
`bool isSecOn = true;
int pirPin = 13;`

Termosztát értékei, alapbeállításai:
`bool isHeatingOn = false;
double currentTemp = 0;
double wantedTemp = 0;`

Az időzítő értékét tároló változó:
`unsigned long sendDataPrevMillis1;`

A setup és a szenzorok alapbeállítása, alapértékek felvétele:
`void setup() {
  Serial.begin(9600);
  WiFi.begin(ssid, password);`

Az adatbázis eléréi útja, valamint titkos kulcsa a hozzáféréshez:
  `Firebase.begin("smarthome-335e5-default-rtdb.europe-west1.firebasedatabase.app", "OMwMInlPA7HzxP8Nu1xcC6pmevQUrDQAhhBKRCdy");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }`

A szenzorok bekapcsolása, és alapbeállítások:
  `dht.begin();
  pixels.begin();
  heat.begin();
  heat.setBrightness(50); 
  heat.fill(heat.Color(0, 0, 255));
  heat.show();`

Kalibrálás, lehetséges értékek meghatározása:
fényérzékelő bekapcsolása

  `pinMode(sensorPin, INPUT);
  sensorValue = analogRead(sensorPin);`

  Fényérzékelő konfigurálása:

  `pinMode(LED_BUILTIN, OUTPUT);
  digitalWrite(LED_BUILTIN, HIGH);
  while (millis() < 3000) {
    sensorValue = analogRead(sensorPin);`

Maximum szenzorérték beállítása:

    `if (sensorValue > sensorMax) {
      sensorMax = sensorValue;
    }`

    Minimum szenzorérték beállítása:

    `if (sensorValue < sensorMin) {
      sensorMin = sensorValue;
    }
  }
  digitalWrite(LED_BUILTIN, LOW);`

Bekapcsolásnál az adatbázisban lévő adatok kiolvasása:

`if(Firebase.getBool(firebaseData,"/Control/LED control/Auto") != isAuto){
    isAuto = firebaseData.boolData();
  }
  if(Firebase.getInt(firebaseData,"/Control/LED control/Brightness") != 0){
    LEDisOn = true; 
  }
  else{
    LEDisOn = false;
  }`

  Mozgásérzékelő szenzor beállítása

  `pinMode(pirPin, INPUT);
  if(Firebase.getBool(firebaseData, "/Control/Security/On") != isSecOn){
    isSecOn = firebaseData.boolData();
  } 
}`

Biztonsági rendszer beállításai:

`int secIndex = 0;
char secState = digitalRead(pirPin) == HIGH ? 'h' : 'l';
void Security(){
  if (secState == 'l' and digitalRead(pirPin) == HIGH)
  {
    if(Firebase.getBool(firebaseData, "/notification/status")){
    Firebase.setBool(firebaseData, "/notification/status", !firebaseData.boolData());  
    Serial.println("alert");
    }
  }
  secState = digitalRead(pirPin) == HIGH ? 'h' : 'l';
}`

hőmérsékletérzékelő adatainak felküldése, és lekérése az adatbázisba

`void temp(){
  Firebase.setFloat(firebaseData,"/Control/Heating/currTemp", dht.readTemperature());
  Firebase.setFloat(firebaseData,"/Control/Heating/Humidity", dht.readHumidity());
  if (Firebase.getDouble(firebaseData, "/Control/Heating/Temp") != wantedTemp) {
      wantedTemp = firebaseData.doubleData();
  }
  currentTemp = dht.readTemperature();
}  
unsigned long sendDataPrevMillis = 0;`

A lámpa beállításai és manuális műküdése:

`void autoLed(){
  sensorValue = analogRead(sensorPin);
  sensorValue = map(sensorValue, sensorMin, sensorMax, 0, 100);
  sensorValue = constrain(sensorValue, 0, 100); 
  pixels.setBrightness(sensorValue);
  for(int i=0; i<NUMPIXELS; i++) {
    pixels.setPixelColor(i, pixels.Color(redValue, greenValue, blueValue));
  }
  pixels.show();
}`

lámpa manuális működése

`void led(){
  pixels.setBrightness(brightness);
  for(int i=0; i<NUMPIXELS; i++) {
    pixels.setPixelColor(i, pixels.Color(redValue, greenValue, blueValue));
    pixels.show();
  }
}`

A radiátor hőmérsékletét jelző függvények:

`int red = 0;
int green = 0;
int blue = 255;
bool heatingRunedOnce = false;`

felmelegedik

`void heating(){
  for(int i = green; i<=255; i++){
    heat.fill(heat.Color(red, green, blue));
    heat.show();
    green = i;
    delay(10);
  }
 for(int i = blue; i>=0; i--){
    heat.fill(heat.Color(red, green, blue));
    heat.show();
    blue = i;
    delay(10);
  }
  for(int i = red; i<=255; i++){
    heat.fill(heat.Color(red, green, blue));
    heat.show();
    red = i;
    delay(10);
  }
   for(int i = green; i>=0; i--){
    heat.fill(heat.Color(red, green, blue));
    heat.show();
    green = i;
    delay(10);
  }
}`

lehűl

`void revHeating(){
  for(int i = green; i<=255; i++){
    heat.fill(heat.Color(red, green, blue));
    heat.show();
    green = i;
    delay(10);
  }
  for(int i = red; i>=0; i--){
    heat.fill(heat.Color(red, green, blue));
    heat.show();
    red = i;
    delay(10);
  }
  for(int i = blue; i<=255; i++){
    heat.fill(heat.Color(red, green, blue));
    heat.show();
    blue = i;
    delay(10);
  } 
  for(int i = green; i>=0; i--){
    heat.fill(heat.Color(red, green, blue));
    heat.show();
    green = i;
    delay(10);
  }
}`

Az alábbi függvény jelzi, hogy történt-e változás az adatbázisban tárolt adatokban:

`void Check() {
  temp();
  if(Firebase.getBool(firebaseData,"/Control/LED control/Auto")){
    if(firebaseData.boolData() == true){
      isAuto = true;
    }
    else{
      isAuto = false;
    }  
  }
    if (Firebase.getInt(firebaseData, "/Control/LED control/Colors/Red") != redValue) {
      redValue = firebaseData.intData();
    }
    if (Firebase.getInt(firebaseData, "/Control/LED control/Colors/Green") != greenValue) {
      greenValue = firebaseData.intData();
    }
    if (Firebase.getInt(firebaseData, "/Control/LED control/Colors/Blue") != blueValue) {
      blueValue = firebaseData.intData();
    }
    if (Firebase.getInt(firebaseData, "/Control/LED control/Brightness") != brightness) {
      brightness = firebaseData.intData();
    }
    if(Firebase.getBool(firebaseData,"/Control/Security/On")){
    if(firebaseData.boolData() == true){
      isSecOn = true;
    }
    else{
      isSecOn = false;
    }  
  }
   if(Firebase.getBool(firebaseData,"/Control/Heating/On")){
    if(firebaseData.boolData() == true){
      isHeatingOn = true;
    }
    else{
      isHeatingOn = false;
    }  
  }
}`


A **loop** függvény. Folyamatosan lefut egymás után, amíg nem adunk más utasítást.

`void loop() {
  //az adatbázisban lévő adatoknak megfelelően futnak le a megfelelő függvények
  if(isHeatingOn == true and currentTemp < wantedTemp and heatingRunedOnce == false){
    heating();
    Serial.print("fűtés bekapcsolva");
    heatingRunedOnce = true;
  }
  else if(isHeatingOn == true and currentTemp >= wantedTemp){
    revHeating();
    heatingRunedOnce = false;
  }
  if(brightness != 0){
    if(isAuto == true){
      autoLed();
    }
    else if(isAuto == false){
      led();    
    }
  }
  else if(brightness == 0){
    pixels.setBrightness(0);
    pixels.show();
  } 
  if(isSecOn){
    Security();
  }`

  Másfél másodpercenként ellenőrzi, hogy törént-e változás

  `if (millis() - sendDataPrevMillis > 1500)
  {
    Serial.println("check");
    Check();
    sendDataPrevMillis = millis();
    Serial.println(brightness);
    Serial.println(isSecOn);
  }
}`
