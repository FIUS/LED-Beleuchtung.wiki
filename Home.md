# How-To Animationen für LEDs
1. Clone das Projekt
2. Importiere das Projekt in die Arduino IDE
3. Erstelle einen neuen Tab für die Animation\
Der Name muss wie folgt aussehen: Method\<nummer\>.ini, wobei \<nummer\> durch die letze Nummer der Methoden + 1 ersetzt werden muss.
4. Im neuen Tab **muss** eine Methode erstellt werden, die wie folgt aussieht:
```c++
void method1(){
  
}
```
Wobei auch hier wieder die Nummer ersetzt werden muss.

## Mögliche Befehle der LED Libary ([Adafruit Neopixel](https://learn.adafruit.com/adafruit-neopixel-uberguide/arduino-library-use))

### Farbe für eine spezielle LED setzten
```c++
/*
* n = Die ID der LED (mit 0 Index)
* red = Der Rot-Anteil der Farbe (0-255)
* green = Der Grün-Anteil der Farbe (0-255)
* blue = Der Blau-Anteil der Farbe (0-255)
*/
strip.setPixelColor(n, red, green, blue);
```

