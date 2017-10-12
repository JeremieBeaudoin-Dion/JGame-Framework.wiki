The ImageHandler extends the [JFrame](https://docs.oracle.com/javase/7/docs/api/javax/swing/JFrame.html) and show images on screen. The principal method of this class is update() which works with a basic double buffer and shows any Displayable on screen. 

Depending on the Displayable, it will call the right method in the buffer to show that image. To show a Java.Shape, use the DisplayableShape class. For images, the DisplayableImage is used and for text, the DisplayableText.

The method setRenderingQuality() will set some values for the buffer about certain images. It is currently set at high values and with a strong anti-aliasing, which is very helpful to print smooth text and basic shapes.

see [Display](https://github.com/JeremieBeaudoin-Dion/JGame-Framework/wiki/Display)