# Image Recognition

Recognises small pictures of the digits 1 to 9 by comparing them, pixel by pixel, with saved examples. The digit with the most matching pixels wins.

## Credit

This is a learning project. The code and method follow the [Image Recognition tutorial](https://pythonprogramming.net/image-recognition/) by sentdex (pythonprogramming.net).

## Run it

```bash
pip install pillow numpy matplotlib
python3 imagerec.py
```

It reads `images/test.png` and shows a chart of how many pixels matched each digit. To try another picture, change the file name on the last line of `imagerec.py`. Pictures must be 8x8 pixels.
