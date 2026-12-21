const uint8_t PIN_BTN = 3;
const uint8_t PIN_LED = 13;


unsigned long startMillis = 0;
unsigned long tSens = 0;   
unsigned long tLog = 0;

uint8_t h = 12, m = 0, s = 0;


float ringT[5];
uint8_t ri = 0, rc = 0;


float minT, maxT;
bool mmInit = false;


uint8_t mode = 0;
bool lastBtnState = HIGH;

float temperature = 25.0;
float pressure = 1013.0;
float humidity = 50.0;

void setup() {
  Serial.begin(9600);
  
  pinMode(PIN_BTN, INPUT_PULLUP);
  pinMode(PIN_LED, OUTPUT);
  digitalWrite(PIN_LED, LOW);

  
  startMillis = millis();
  tSens = millis();  
}

void loop() {
  unsigned long ms = millis();

  
  unsigned long elapsed = ms - startMillis;
  h = (elapsed / 3600000UL) % 24;
  m = (elapsed / 60000UL) % 60;
  s = (elapsed / 1000UL) % 60;

  
  if (h == 0 && m == 0 && s < 2) {
    mmInit = false;
  }


  if (ms - tSens >= 2000) { 
    tSens = ms;

  }
    temperature = random(200, 301) / 10.0f;   
}
