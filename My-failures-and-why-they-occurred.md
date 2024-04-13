This project was riddled with wrong steps from the beginning. To begin, the biggest misstep was assuming that this would be an easy project. It was the opposite. 

While my own failures are exactly that, there are a few external factors that inhibited my progress on this project. For starters, there is almost zero documentation for the HX8375D driver board, which only exists in a temporary data sheet and the libraries that were written by Adafruit. The only way I was able to find the right initialization sequence is from the Adafruit library. 

I struggled to even get communication with the board, which took a long time to research and figure out. I finally got it to initialize, but with no time left to do anything else. 

The issue with this project is that all existing code is written for the Arduino IDE, with too many dependencies to count. This board was never meant to be used in this capacity. All existing functions within the Adafruit GFX library are written using the overarching Arduino master library, which I am not able to use with embedded C. 

I decided to start writing my own libraries, to no avail. The small library that I was able to cobble together consists of enough to initialize the board and set the window address for future graphic capabilities. However, that will take someone smarter than myself to figure out. 