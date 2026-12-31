# Spaceshoot

[Click To Demo](https://youtu.be/XYlErwLlYoA)

a space themed endless arcade game for the arduino uno r4 with an ili9341 tft touch display. You play as bean (stardance reference) and can move left and right to avoid asteroids and live as long as you can

you can collect hearts to regain some lives, you also have a score which will increase as you progress and you should aim to score as much as you can (the high score is stored in eeprom).

btw
components, prices and buying links are in [bom.csv](bom.csv)



## Wiring And Power

no external wiring needed tbh the tft display sits on top of the arduino headers so zero jumper wires or messy connections

we can configure and flash it and also power it up and play through usb cable using a phone, laptop, pc or powerbank


## How to Play

- Tap the screen to start the game
- touching on the left of the screen will move you to the left
- Touch right to move right
- do not touch any asteroids (you will lose a life for each asteroid you touch)
- after every 350 score a heart will appear which you can collect to regain some lives
- after every 100 score the game will change color and become a little bit faster
- survive as long as you can and set a new high score

## Hardware Used

- Arduino UNO R4
- ILI9341 TFT Touch Display

## Features

- Touch based controls
- Auto difficulty increase with score
- Theme colors change every 100 score
- Heart pickup system after every 350 score
- High score saved in EEPROM
- Random asteroid spawning
- Simple home screen and game over screen

## Images

![Start Screen](Images/startscrnn.jpeg)

![In Game](Images/ingame.jpeg)

![Game Over](Images/gameover.jpeg)

![Display Issue](Images/tiltedduetolinesondisplay.jpeg)

---

i journaled and devlogged this project properly on stardance, though i could not ship it there due to some reason: https://stardance.hackclub.com/projects/7423