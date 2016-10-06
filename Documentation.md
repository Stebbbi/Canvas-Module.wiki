.getPixel(x, y)
----------
getPixel gets the color value of a certain pixel.

    c = new Canvas(canvas, image);
    p = c.getPixel(50, 50);
    console.log(p)
    //Object {pos: 240200, red: 77, green: 78, blue: 63, alpha: 255}

You can edit the pixels color

    c = new Canvas(canvas, image);
    p = c.getPixel(50, 50);
    console.log(p);
    //Object {pos: 240200, red: 77, green: 78, blue: 63, alpha: 255}
    p.red = 255;
    p.blue = 40;
    p.green = 60;
    p.save();
    p.putImageData();
    console.log(p);
    //Object {pos: 240200, red: 255, green: 40, blue: 60, alpha: 255}

.setPixel(x, y, red, green, blue, alpha)
--------
setPixel changes the color of a pixel

    c = new Canvas(canvas, image);
    c.setPixel(50, 50, 255, 40, 60, 255);
    
.fill(red, green, blue, alpha)
-------
Fills the entire canvas with the specified color

    c = new Canvas(canvas, image);
    c.fill(255, 40, 60, 255);
    
