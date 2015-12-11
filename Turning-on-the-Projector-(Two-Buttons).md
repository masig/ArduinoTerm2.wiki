`/*`
`Adafruit Arduino - Lesson 6. Inputs`
`*/`


`int ledPin = 5; /*Pin 5 is linked to the ledPin*/`

`int buttonApin = 9; /* Pin 9 is linked to the first button    */`

`int buttonBpin = 8; /* Pin 8 is linked to the second button */`

`byte leds = 0;`

`void setup() `

`{`
  `pinMode(ledPin, OUTPUT);            /*Port 5 sends an output*/`

  `pinMode(buttonApin, INPUT_PULLUP);  /*Button 1 receives an input*/`

  `pinMode(buttonBpin, INPUT_PULLUP);  /*Button 2 receives an input*/`

`}`

`void loop() `
`{`
  `if (digitalRead(buttonApin) == LOW) /* If first button is pressed then*/`

  `{`

    `digitalWrite(ledPin, HIGH); /*Port 5 sends power*/`

  `}`

  `if (digitalRead(buttonBpin) == LOW) /*If second button is pressed then*/`

  `{`
    `digitalWrite(ledPin, LOW); /*Port 5 stops sending power.*/`
  `}`

`}`