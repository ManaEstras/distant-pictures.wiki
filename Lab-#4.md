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

