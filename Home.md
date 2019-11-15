# Color Detector wiki!<br>
* ## **HOW TO REGISTER COLOR** </br>

` if (minimum value < red && red < maximum value && minimum value < green && green < maximum value && minimum value < blue && maximum value < blue )`<br>
   `{`<br>
     `Serial.println("Color_Name / Displayed on console");`<br>
     `lcd.setBacklight(HIGH);`<br>
     `lcd.setCursor(5,1);`<br>
     `lcd.print("Color_Name / Displayed on arduino screen");`<br>
     `delay(1000);`<br>
   `}`<br>
**EXAMPLE**<br>

`  if (53 < red && red < 69 &&  40 < green && green < 60 && 23 < blue && blue < 35)`<br>
    `{`<br>
      `Serial.println("Azul");`<br>
      `lcd.setBacklight(HIGH);`<br>
      `lcd.setCursor(5,1);`<br>
      `lcd.print("Azul");`<br>
      `delay(1000);`<br>
    `}`<br>
 *To get the maximum and minimum value just look at the console*<br><br>
 After the first color in place of the "if" use "else if"after the first color in place of the "if" use "else if"