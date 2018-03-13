# Lab #4 
This assignment includes
A) revisit Blink with your Arduino, 
B) explore cool input components, 
C) write to a text LCD panel,  
D) make your very own timer 
BONUS) make your timer sing!.

## Part A. Revisiting Blink
### Blinking LEDs with Arduino

**a. What line(s) of code do you need to change to make the LED blink (like, at all)?**

`
digitalWrite(LED_BUILTIN, HIGH);   
delay(1000);                       
digitalWrite(LED_BUILTIN, LOW);    
delay(1000);                      
`

**b. What line(s) of code do you need to change to change the rate of blinking?**
`delay(1000);   `

**c. What circuit element would you want to add to protect the board and external LED?**
Resistor

### Digitally toggle LEDs on and off using the Arduino

**a. Which lines do you need to modify to correspond with your button and LED pins?**
`buttonState = digitalRead(buttonPin);`

**b. Modify the code or the circuit so that the LED lights only while the button is depressed. Include your code in your lab write-up.**
`if (buttonState == HIGH) {`
  `  digitalWrite(ledPin, LOW);`
`  } else {`
`    digitalWrite(ledPin, HIGH);`
  `}`

**3. Fading LEDs on and off using Arduino**

The fading from bright to dim and back is done using pulse-width modulation (PWM).

**a) Which line(s) of code do you need to modify to correspond with your LED pin?**

`int ledPin = 9;    // LED connected to digital pin 9`

**b) How would you change the rate of fading?**

`for (int fadeValue = 0 ; fadeValue <= 255; fadeValue += 5) {`

**c) (Extra) Since the human eye doesn't see increases in brightness linearly and the diode brightness is also nonlinear with voltage, how could you change the code to make the light appear to fade linearly?**

## Part B. Advanced Inputs

### 1. Potentiometer

**a. Post a copy of your new code in your lab write-up.**

`void setup() {`
  `// declare the ledPin as an OUTPUT:`
  `pinMode(ledPin, OUTPUT);`
`}`

`void loop() {`
  `// read the value from the sensor:`
  `sensorValue = analogRead(sensorPin);`
  `// turn the ledPin on`
  `digitalWrite(ledPin, HIGH);`
  `// stop the program for <sensorValue> milliseconds:`
  `delay(sensorValue);`
  `// turn the ledPin off:`
  `digitalWrite(ledPin, LOW);`
  `// stop the program for for <sensorValue> milliseconds:`
  `delay(sensorValue);`
`}`

### 2. Force Sensitive Sensor

**a. What resistance values do you see from your force sensor?**

**b. What kind of relationship does the resistance have as a function of the force applied? (e.g., linear?)**

![](https://at.or.at/hans/misc/itp/pcomp/fsr_fig1.gif)

**c. Can you change the LED fading code values so that you get the full range of output voltages from the LED when using your FSR?**

_Reads an analog input pin, maps the result to a range from 0 to 255 and uses_
  _the result to set the pulse width modulation (PWM) of an output pin._
  _Also prints the results to the Serial Monitor._

`const int analogInPin = A0;  // Analog input pin that the potentiometer is attached to`
`const int analogOutPin = 9; // Analog output pin that the LED is attached to`

`int sensorValue = 0;        // value read from the pot`
`int outputValue = 0;        // value output to the PWM (analog out)`

`void setup() {`
  `// initialize serial communications at 9600 bps:`
  `Serial.begin(9600);`
`}`

`void loop() {`
  `// read the analog in value:`
  `sensorValue = analogRead(analogInPin);`
  `// map it to the range of the analog out:`
  `outputValue = map(sensorValue, 0, 1023, 0, 255);`
  `// change the analog out value:`
  `analogWrite(analogOutPin, outputValue);`

  `// print the results to the Serial Monitor:`
  `Serial.print("sensor = ");`
  `Serial.print(sensorValue);`
  `Serial.print("\t output = ");`
  `Serial.println(outputValue);`

  `// wait 2 milliseconds before the next loop for the analog-to-digital`
  `// converter to settle after the last reading:`
  `delay(2);`
`}`

## Part C. Writing to the LCD

**a. What voltage level do you need to power your display? b. What voltage level do you need to power the display backlight?**

• Low power operation support:
 2.7 to 5.5V
• Wide range of liquid crystal display driver power
 3.0 to 11V

**b. What was one mistake you made when wiring up the display? How did you fix it?**

I was connecting it inverted at first. 

**c. What line of code do you need to change to make it flash your name instead of "Hello World"?**

`lcd.print("hello, world!");` => lcd.print("Mana");

**d. Include a copy of your Lowly Multimeter code in your lab write-up.**

`void setup() {`
  `lcd.begin(16, 2);`
  `lcd.print("hello, world!");`
`}`

`void loop() {`
  `sensorValue = analogRead(analogInPin);`
  `lcd.print(sensorValue);`
  `lcd.display();`
  `delay(500);`
  `lcd.clear();`
`}`

**e. Include a copy of your FSR thumb wrestling code in your lab write-up**

`void setup() {`
  `lcd.begin(16, 2);`
  `lcd.print("wrestling!");`
`lcd.display();`
`}`

`void loop() {`
  `sensorValue1 = analogRead(analogInPin1);`
  `sensorValue2 = analogRead(analogInPin2);`
`if(sensorValue1 >sensorValue2) lcd.print("1 is winning");`
`else lcd.print("2 is winning");`
  `lcd.display();`
  `delay(500);`
  `lcd.clear();`
`}`

## Part D. Timer

**a. Make a short video showing how your timer works, and what happens when time is up!**

**b. Post a link to the completed lab report to the class Slack.**

## Part E. Tone

**a. How would you change the code to make the song play twice as fast?**

`int pauseBetweenNotes = noteDuration * 1.50;`

**b. What song is playing?**

Star Wars Theme
