function debug(...args):void;
 - Prints messages into the console for debugging

function rand():number;
 - Returns a floating-point value between 0 (inclusive) and 1 (exclusive)

function rand(max:number):number;
 - Returns an integer value between 0 (inclusive) and max (exclusive)

function rand(min:number, max:number):number;
 - Returns a floating-point value between min (inclusive) and max (exclusive)

function rand(min:number, max:number, ignored:any):number;
 - Returns an integer value between min (inclusive) and max (exclusive)

function abs(value:number):number;
 - Returns the absolute value of value

function floor(value:number):number;
 - Returns value rounded down to the nearest integer

function round(value:number):number;
 - Returns value rounded to the nearest integer

function ceil(value:number):number;
 - Returns value rounded up to the nearest integer

function sqrt(value:number):number;
 - Returns the square root of value

function cos(angle:number):number;
 - Returns the cosine of angle, given in radians

function sin(angle:number):number;
 - Returns the sine of angle, given in radians

function atan2(y:number, x:number):number;
 - Returns the arc tangent of y/x

function tan(angle:number):number;
 - Returns the arc tangent of angle, given in radians

function min(...value):number;
 - Returns the lowest of the given values

function max(...value):number;
 - Returns the highest of the given values

function vectorLength(...args):number;
 - Returns the root of the sum of each argument squared

function angleDifference(angleA, angleB):number
 - Returns the difference between two angles given in radians

function setFPS(fps:number):void;
 - Sets the target framerate that the game should update at.

function setPen(R:number, G:number, B:number):number;
 - Sets the current drawing color. Returns a color.

function setPen(color:number):number;
 - Sets the current drawing color. Returns a color.

function setFont(font:FontResource):void;
 - Sets the font used by the text() function.

function setLED(R:number, G:number, B:number):void;
 - Sets the LED color on supported hardware.

function setTexture(texture:ImageResource):void;
 - Sets the texture to be used by the image() function.

function setMirrored(mirror:boolean):void;
 - Sets if the following image() calls should be flipped horizontally.

function setFlipped(flip:boolean):void;
 - Sets if the following image() calls should be flipped vertically.

function setTransparent(transparent:boolean):void;
 - Sets if the following image() calls should support transparency.

function getWidth():number;
 - Returns the screen's width in pixels.

function getHeight():number;
 - Returns the screen's height in pixels.

function getWidth(image:ImageResource):number;
 - Returns the image's width in pixels.

function getHeight(image:ImageResource):number;
 - Returns the image's height in pixels.

function clear():void;
 - Fills the entire screen with the current pen's color.

function image():void;
 - Draws the active texture onto the screen at position 0, 0.

function image(texture:ImageResource):void;
 - Draws texture onto the screen at position 0, 0.

function image(X:number, Y:number):void;
 - Draws the active texture onto the screen at position X, Y.

function image(texture:ImageResource, X:number, Y:number, rotation?:number, scale?:number):void;
 - Draws texture onto the screen at position X, Y.

function text(message:string, x?:number, y?:number):void;
 - Draws text onto the screen.

var UP:boolean;
 - True while button is pressed, false otherwise. Mapped to arrow up or I on PC.

var DOWN:boolean;
 - True while button is pressed, false otherwise. Mapped to arrow down or K on PC.

var LEFT:boolean;
 - True while button is pressed, false otherwise. Mapped to arrow left or J on PC.

var RIGHT:boolean;
 - True while button is pressed, false otherwise. Mapped to arrow right or L on PC.

var A:boolean;
 - True while button is pressed, false otherwise. Mapped to key A or Control on PC.

var B:boolean;
 - True while button is pressed, false otherwise. Mapped to key S or Shift on PC.

var C:boolean;
 - True while button is pressed, false otherwise. Mapped to key F or X on PC.

var D:boolean;
 - True while button is pressed, false otherwise. Mapped to key D or Z on PC.
