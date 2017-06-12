Once you have the software installed you can open it up and we will configure the interface so you can program the board. Once the software is open the first step is to configure Arduino so it knows what board we are using. The following values will need to be set in the _Tools_ menu. 

You may have a different port label than _ttyACM0_ you may have something that looks like _COM12_. If there is more than one you can determine through trial and error or using (Windows: Device Manager) or (Linux: dmesg).
![](https://github.com/Mango-kid/maciot/raw/master/images/board_setup.png)

***
Now in the programming field we need the following code. Take a look at the comments in the code to gain a better understanding of how the program is operating. 
```c
/* the setup function is called once on startup */
void setup() {

  pinMode(SWITCH0, INPUT_PULLUP); // set the switch to an input with pullup
  pinMode(LED0, OUTPUT); // set LED0 to an output

}
/* Everything in this loop is done forever */
void loop() {

  int sensorVal = digitalRead(SWITCH0); // read the switch and write to sensorVal

  if (sensorVal == HIGH) { // check the switch state and turn the LED on or off. 
    digitalWrite(LED0, LOW);
  } else {
    digitalWrite(LED0, HIGH);
  }
}

``` 