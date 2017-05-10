# Software Discription


## Flow Diagram for Danger Noodle™
![Flow Diagram](https://github.com/parthbarca08/ECE_387_MIDTERM/blob/master/Capture.JPG?raw=true)
The flow diagram shows my thinking about how i was going to go about programming Danger Noodle™. So the initial state is always going to be the 'system reset' state. This makes sure that the game starts with the initial values, it is a software reset of the Arduino. Next it will draw both the apple and the danger apple's and the Danger Noodle™ on the screen in the initialized positions. The danger apples however will be constantly moving in a random pattern in their defined bounds. Next, I detect if the snake has changed its direction, i need not check if the snake has moved but rather see if the snake has changed its initial direction. Following the directional check, I see if the snake has either collided with itself or any of the 4 danger apple's. If so it goes to the system reset state and re-initializes the game and the flow chart continues again. However, if there is not a collision detected it checks to see if the Danger Noodle™ had hit an apple. If it has hit an apple the the Danger Noodle™ length increases by one unit and continues the loop from the directional check state.  

### Accelerometer
#### Directional Movement

A major problem in my earlier versions of Danger Noodle™ was that the readings from the accelerometer were so sensitive that the Danger Noodle™ would sometimes just end up doubling back on itself. This however was corrected by putting a check into the part of the code that deals with directionality and uses checks to see if its counterpart is being called when heading in a specific direction. Also, The code allows the Danger Noodle™ to wrap around the LED Matrix in effortless fashion. The reason behind not putting any boundaries was totally up to my interpretation of the game, and the reason one would put boundaries to not accommodate for wrapping is to increase difficulty. I however elected to use Danger Apples™ to create the same amount of difficulty but in a new way.
```
void newDirection() {
  if (myIMU.ay <= myIMU.ax && myIMU.ay <= (-1 * threshold)) { // This allows the Snake to travel in the downward direction.
    if (dir != up){
      dir = down;
      Serial.println("normal:"); 
    }
    Serial.println("double back:"); 
  } else if (myIMU.ay >= myIMU.ax && myIMU.ay >= threshold) {
    if (dir != down){
      dir = up;
      Serial.println("normal:"); 
    }
    Serial.println("double back:"); 
  } else if (myIMU.ax >= myIMU.ay && myIMU.ax >= threshold) {
    if (dir != right){
      dir = left;
      Serial.println("normal:"); 
    }
    Serial.print("double back:"); 
  } else if (myIMU.ax <= myIMU.ay && myIMU.ax <= (-1 * threshold)) {
    if (dir != left){
      dir = right;
      Serial.println("normal:"); 
    }
    Serial.println("double back:"); 
  }
  
  if (dir == down) { // DOWN
    newCoord[1] -= 1;
    if(newCoord[1] < 0){
      newCoord[1] = 15;
    }
  } else if (dir == up) { // UP
    newCoord[1] += 1;
    if(newCoord[1] > 15){
      newCoord[1] = 0;
    }
  } else if (dir == left) { //LEFT
    newCoord[0] -= 1;
    if(newCoord[0] < 0){
      newCoord[0] = 31; 
    }
  } else if (dir == right) { // RIGHT
    newCoord[0] += 1;
    if(newCoord[0] > 31){
      newCoord[0] = 0;
    }
  }
}
````
### LOGIC
#### Place Danger
The below does a lot of checks to see if there will be a collision for a Danger Apple™. So essentially what the program is doing is that it is doing conditional checks with the known to be 'true' value and then in the case that it is not 'true' it will iterate through the while loop to see if the Danger Noodle™ is at the random Danger Apple™ position. This method goes though each iteration to see if there will indeed be a place the position of the Noodle in reference to where the Danger Apple™ will be placed, and avoids placing on top of the snake.

```
void placeDanger(void) { // same concept as placeApple(), 
    boolean check;
  while(check == 0) {
    int deathX = random(0,31);
    int deathY = random(0,15);
  for (int i = 0; i < len; i++) {
    if(positionX != noodleX[i] && positionY != noodleY[i]) { // this checks if the Danger Apple will be placed in the position of the snake.. 
      dangerPos_1[0] = deathX;
      dangerPos_1[1] = deathY;
      check = 1;
      }
    .
    .
    .
````
#### Place Food
The following does exactly the same as placeDanger(), however the slight difference is that the Danger Apples™ are constantly moving.

```void placeFood(void) { 
    boolean check;
      while(check == 0) {
        int newX = random(1,31);
        int newY = random(1,15);
      for (int i = 0; i < len; i++) {
       if (positionX != noodleX[i] && positionY != noodleY[i]) { // this check if the apple will be placed in the position of the snake
        applePosX = newX;
        applePosY = newY;
        check = 1; // indicates wheather loop is done
      }
    }  
  }
} 
````
#### Game Mechanics/Movement
In this code there is the mechanics to add length to the Danger Noodle™, and also to continue to moving in it current direction.
So, for the first part of the code, there is a check to see if the snake hits itself. Next it checks if there is a Apple that is hit, if so it increases the length of the Danger Noodle™ by 1. It also checks to see if there a collision of a Danger Apple™, if so then it resets the game. The purpose of the Danger Apples™ is to act as a difficulty element to the game. If none of the following happen, the Danger Noodle™ carries on as it does.

```
void moveCheck(void) {
   for (int i = 0; i < len; i++) {
  if (positionX == noodleX[i] && positionY == noodleY[i]) { // This checks to see if the movement of the snake is hitting itself,
   death();                                          // if so, then it prompts the Game Over Screens, and does a system rst.
   resetSnek();
   reset();
   }
  else if (positionX == applePosX && positionY == applePosY) {                      // This increases the length of the snake if an apple is hit,
   noodleX[len] = positionX;                       // also places a new apple on the screen.
   noodleY[len] = positionY;
   len = len + 1;
   count = count + 1;
   placeFood();
  }
  else if (positionX == dangerPos_1[0] && positionY == dangerPos_1[1]) {                    // This detects if the snake hits a Danger Apple, and prompts the reset screens
   noodleX[len] = positionX;
   noodleY[len] = positionY;                    
   resetSnek();
   delay(2000);
   SCORE();                                        // also prompts the score
   reset();
     .
     . 
     .
 else{
      for(int i = 0; i < len; i++) {                // if nothing is hit, the snake is just going to keep moving.
      noodleX[i] = snake[i+1][0];
      noodleY[i] = snake[i+1][1];
      }
      noodleX[len-1] = positionX;
      noodleY[len-1] = positionY;
  }
````
### RGB LED MATRIX
#### Scroll Text:
 This is code for being able to scroll on the RGB LED matrix. It utilizes pointers to refer to the character arrays, so that they can then be scrolled across the LED Matrix.
```
#define F2(progmem_ptr) (const __FlashStringHelper *)progmem_ptr
const char str_1[] PROGMEM = "DANGER NOODLE!! Place Controller On Table!";
int    textX = matrix.width(),
       textMin = sizeof(str) * -12,
       hue = 0;
    .
    .
    .
````

#### Danger/Reset Snek
So, this is just uses the above to create a scroll text. A major flaw for these methods [DANGER() & resetSnek()] was the fact that it would never break out of the while loop.. Thus i had to create a timer and manually time how long each message would take to traverse the screen and to allow it to break out of the loop.
 
```
void DANGER () {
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
This method just "draws" the colors of the snake as well as updated the length of the snake. The head of the Danger Noodle™ is Red so it is easier to differentiate from the body, which is Blue.
```
void drawSnake() {
  for (int i = 0; i < len; i++) {  // This is just adding color/drawing the snake.
    matrix.drawPixel(snake[i][0], snake[i][1], matrix.Color333(0 , 255, 255)); //blue
    matrix.drawPixel(snake[len-1][0], snake[len-1][1], matrix.Color333(255, 0, 0)); /red
  } 
}
````

#### Draw Apple:
This method just draws the stationary Green Apple. Uses the Adafruit library...
```
void drawApple() {
  matrix.drawPixel(applePos[0], applePos[1], matrix.Color333(0,7,0));            // draws the apple at the generated position
}
````

#### Draw Danger Apples:
This method draws the random danger apples whixh are represented as 4 random colors on the screen. Also uses the Adafruit library...
```
void drawDanger() {                                                              // draws the Danger Apples at the generated positions
  matrix.drawPixel(dangerPos_1[0], dangerPos_1[1], matrix.Color333(random(0,255) ,random(0,255) ,random(0,255)));
    .
    .
    .
}
````

#### Draw Score:
This just displays the number of Green Apples that the Danger Noodle hits. Also uses the Adafruit library...
```
void SCORE() {
  erase();                                                      // This takes the score, and displays it.
  matrix.setCursor(1,0);
  matrix.setTextSize(1);
  matrix.setTextColor(matrix.Color333(255, 0 , 0));
  matrix.print('S');
  matrix.setTextColor(matrix.Color333(255, 0 , 0));
  matrix.print('C');
    .
    .
    .
  matrix.setCursor(13,9);
  matrix.setTextSize(1);
  matrix.setTextColor(matrix.Color333(255, 0 , 0));
  matrix.print(count);
  delay(2000);
}
````

#### Game Over:
This displays the Game Over screen, calls the SCORE() method and erases the screen. Also uses the Adafruit library...
```
void youdied() {
  SCORE();                                               // This is the death screen.
  erase();
  
  matrix.setCursor(5,0);
  matrix.setTextSize(1);
  matrix.setTextColor(matrix.Color333(255, 0 , 0));
  matrix.print('G');
  matrix.setTextColor(matrix.Color333(255, 0 , 0));
  matrix.print('A');
    .
    .
    .
   
  matrix.setCursor(5,9);
  matrix.setTextColor(matrix.Color333(255, 0 , 0));
  matrix.print('O');
  matrix.setTextColor(matrix.Color333(255, 0 , 0));
  matrix.print('V');
    .
    .
    .
  delay(2000);
}
````


