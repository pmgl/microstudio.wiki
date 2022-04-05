# microStudio core API cheatsheet
 
## screen
 
|member|description|
|-|-|
|**screen.width**|The current width of the screen in microStudio units|
|**screen.height**|The current height of the screen in microStudio units|
|**screen.clear**( [color] )|Clears the screen (fills it in black, or in the optional color argument passed)|
|**screen.setColor**( color )|Sets the color for subsequent drawing operations.|
|**screen.setAlpha**( opacity )|Sets the opacity of subsequent drawing operations, in the range [0 .. 1]|
|**screen.setBlending**( blending )|Sets the blending mode for subsequent drawing operations|
|**screen.setLinearGradient**( x1, y1, x2, y2, color1, color2 )|Sets a linear gradient for subsequent drawing operations|
|**screen.setRadialGradient**( x, y, radius, color1, color2 )|Sets a radial gradient for subsequent drawing operations|
|**screen.setFont**( font_name )|Sets the name of the font to use for subsequent text drawing operations|
|**screen.setTranslation**( tx, ty )|Translates the screen coordinates|
|**screen.setScale**( sx, sy )|Scales the screen coordinates|
|**screen.setRotation**( rotation )|Rotates the screen coordinates|
|**screen.setDrawAnchor**( x, y )|Sets the anchor (pivot) point for drawing elements. Range for x and y: [-1 .. 1]|
|**screen.setDrawRotation**( rotation )|Sets a rotation angle for drawing elements, around their anchor point|
|**screen.setDrawScale**( x, y )|Sets the drawing scale for elements, on their x-axis and y-axis|
|**screen.fillRect**( x, y, width, height [,color] )|Draws a filled rectangle|
|**screen.fillRoundRect**( x, y, width, height, roundness [,color] )|Draws a filled rounded rectangle|
|**screen.fillRound**( x, y, width, height [,color] )|Draws a filled round shape (ellipse or circle depending on your arguments)|
|**screen.drawRect**( x, y, width, height [,color] )|Draws a rectangle outline|
|**screen.drawRoundRect**( x, y, width, height, roundness [,color] )|Draws a rounded rectangle outline|
|**screen.drawRound**( x, y, width, height [,color] )|Draws a round shape outline (ellipse or circle depending on your arguments)|
|**screen.drawSprite**()||
|**screen.drawSpritePart**()||
|**screen.drawMap**()||
|**screen.drawText**()||
|**screen.drawTextOutline**()||
|**screen.textWidth**()||
|**screen.setLineWidth**()||
|**screen.setLineDash**()||
|**screen.drawLine**()||
|**screen.drawPolygon**()||
|**screen.drawPolyline**()||
|**screen.fillPolygon**()||
|**screen.setCursorVisible**()||
|**screen.loadFont**()||
|**screen.isFontReady**()||

## audio

|member|description|
|-|-|
|**audio.beep**()||
|**audio.cancelBeeps**()||
|**audio.playSound**( "mysound" )|Starts playing the sound "mysound" and returns a sound object (see below)|
|**audio.playMusic**( "mymusic" )|Starts playing the music "mymusic" and returns a music object (see below)|

## sound

|member|description|
|-|-|
|**sound.setVolume( volume )**||
|**sound.setPitch( pitch )**||
|**sound.setPan( pan )**||
|**sound.stop()**||

## music

|member|description|
|-|-|
|**music.setVolume( volume )**||
|**music.stop()**||
|**music.play()**||
|**music.getDuration()**||
|**music.getPosition()**||
|**music.setPosition( position )**||


## keyboard

|member|description|
|-|-|
|**keyboard.press**||
|**keyboard.release**||

## gamepad

|member|description|
|-|-|
|**gamepad.press**||
|**gamepad.release**||

## asset_manager
 
|member|description|
|-|-|
|**asset_manager.loadFont**()||
|**asset_manager.loadModel**()||
|**asset_manager.loadJSON**()||
|**asset_manager.loadText**()||
|**asset_manager.loadCSV**()||

## touch
 
|member|description|
|-|-|

## mouse

|member|description|
|-|-|
|**mouse.x**||
|**mouse.y**||
|**mouse.pressed**||
|**mouse.left**||
|**mouse.middle**||
|**mouse.right**||

## system

|member|description|
|-|-|
|**system.time**()|Returns the system time in milliseconds (time elapsed since January 1st 1970)|
|**system.language**|Returns the language of the user|
|**system.inputs**|Allows to check which input methods are available on the user's system|
|**system.inputs.keyboard**|Returns 1 if the user's system has a keyboard|
|**system.inputs.mouse**|Returns 1 if the user's system has a mouse pointer|
|**system.inputs.touch**|Returns 1 if the user's system has a touch screen|
|**system.inputs.gamepad**|Returns 1 if there is at least one plugged in, active gamepad|
|**system.prompt**( text, callback)|Prompts the user to enter text and calls `callback( ok, text )`|
|**system.say**( text )|Displays a message to the user, in a dialog box|
|**system.pause**()|Pauses execution. Execution can be resumed with the "play" button in the microStudio interface|
|**system.exit**()|Exits the program|
|**system.preemptive**|Set to 1 by default, can be set to 0 to make the threading system non-preemptive|
|**system.threads**|Holds a list of all the active threads (running or paused).|

## storage
 
|member|description|
|-|-|
|**storage.set**()||
|**storage.get**()||

## Colors

|format|description|
|-|-|
|"rgb(128,160,196)"||
|"rgba(128,160,196,0.5)"||
|"#8090A0"||
|"hsl(200,50%,50%)"||
|"hsla(200,50%,50%,0.25)"||

## Blending modes

See https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/globalCompositeOperation

|blending|description|
|-|-|
|"normal"||
|"additive"||
