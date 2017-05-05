# Software Discription

### Scroll Text:
 This is code for being able to scroll on the RGB LED matrix. It utilizes pointers to refer to the character arrays, so that they can then be scrolled across the LED Matrix.
```#define F2(progmem_ptr) (const __FlashStringHelper *)progmem_ptr
const char str[] PROGMEM = "DANGER NOODLE!! Place Controller On Table!";
int    textX = matrix.width(),
       textMin = sizeof(str) * -12,
       hue = 0;
#define F2(progmem_ptr) (const __FlashStringHelper *)progmem_ptr
const char str_1[] PROGMEM = "DANGER NOODLE!! GAME OVER!!";
int    textX_1 = matrix.width();
````

### Danger/Reset Snek
So, this is just uses the above to create a scroll text. A major flaw for these methods [DANGER() & resetSnek()] was the fact that it would never break out of the while loop.. Thus i had to create a timer and manually time how long each message would take to traverse the screen and to allow it to break out of the loop. 
```void DANGER () {
  erase();                                                                // This is Scroll test for the reset screens
  int flag = 1;
  float start_time = millis();
  float buffer_time = 5000;
  while(flag){
  erase();
  matrix.setTextColor(matrix.ColorHSV(hue, 255, 255, true));
  matrix.setCursor(textX, 1);
  matrix.print(F2(str_1));
  
  if((--textX) < textMin) textX = matrix.width();
  hue+= 7;
  if(hue >= 1536) hue -= 1536;
  
  if(millis()>start_time+buffer_time){
     flag = 0; 
  }
  
  matrix.swapBuffers(true);
  delay(10);
  }
}
````
### Draw Apple:
This method just "draws" the colors of the snake as well as updated the length of the snake.
```void drawSnake() {
  for (int i = 0; i < len; i++) {  // This is just adding color/drawing the snake.
    matrix.drawPixel(snake[i][0], snake[i][1], matrix.Color333(0 , 255, 255));
    matrix.drawPixel(snake[len-1][0], snake[len-1][1], matrix.Color333(255, 0, 0));
  } 
}
````

### Draw Apple:
This method just draws the stationary Green Apple.
```void drawApple() {
  matrix.drawPixel(applePos[0], applePos[1], matrix.Color333(0,7,0));            // draws the apple at the generated position
}
````

### Draw Danger Apples:
This method draws the random danger apples whixh are represented as 4 random colors on the screen.
```void drawDanger() {                                                              // draws the Danger Apples at the generated positions
  matrix.drawPixel(dangerPos_1[0], dangerPos_1[1], matrix.Color333(random(0,255) ,random(0,255) ,random(0,255)));
  matrix.drawPixel(dangerPos_2[0], dangerPos_2[1], matrix.Color333(random(0,255) ,random(0,255) ,random(0,255)));
  matrix.drawPixel(dangerPos_3[0], dangerPos_3[1], matrix.Color333(random(0,255) ,random(0,255) ,random(0,255)));
  matrix.drawPixel(dangerPos_4[0], dangerPos_4[1], matrix.Color333(random(0,255) ,random(0,255) ,random(0,255)));
}
````

### Draw Score:
This just displays the number of Green Apples that the Danger Noodle hits.
```void SCORE() {
  erase();                                                      // This takes the score, and displays it.
  matrix.setCursor(1,0);
  matrix.setTextSize(1);
  matrix.setTextColor(matrix.Color333(255, 0 , 0));
  matrix.print('S');
  matrix.setTextColor(matrix.Color333(255, 0 , 0));
  matrix.print('C');
  matrix.setTextColor(matrix.Color333(255, 0 , 0));
  matrix.print('O');
  matrix.setTextColor(matrix.Color333(255, 0 , 0));
  matrix.print('R');
  matrix.setTextColor(matrix.Color333(255, 0 , 0));
  matrix.print('E');
  matrix.setCursor(13,9);
  matrix.setTextSize(1);
  matrix.setTextColor(matrix.Color333(255, 0 , 0));
  matrix.print(count);
  delay(2000);
}
````

### Game Over:
This displays the Game Over screen, calls the SCORE() method and erases the screen.
```void youdied() {
  SCORE();                                               // This is the death screen.
  erase();
  
  matrix.setCursor(5,0);
  matrix.setTextSize(1);
  matrix.setTextColor(matrix.Color333(255, 0 , 0));
  matrix.print('G');
  matrix.setTextColor(matrix.Color333(255, 0 , 0));
  matrix.print('A');
  matrix.setTextColor(matrix.Color333(255, 0 , 0));
  matrix.print('M');
  matrix.setTextColor(matrix.Color333(255, 0 , 0));
  matrix.print('E');
   
  matrix.setCursor(5,9);
  matrix.setTextColor(matrix.Color333(255, 0 , 0));
  matrix.print('O');
  matrix.setTextColor(matrix.Color333(255, 0 , 0));
  matrix.print('V');
  matrix.setTextColor(matrix.Color333(255, 0 , 0));
  matrix.print('E');
  matrix.setTextColor(matrix.Color333(255, 0 , 0));
  matrix.print('R');
  delay(2000);
}
````



### Flow Diagram for Danger Noole™
![Flow Diagram](https://github.com/parthbarca08/ECE_387_MIDTERM/blob/master/Capture.JPG?raw=true)