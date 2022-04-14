# API cheatsheet

## Drawing

### screen

|||
|-|-|
|screen.width|The current width of the screen in microStudio units|
|screen.height|The current height of the screen in microStudio units|
|screen.clear( [color] )|Clears the screen (fills it in black, or in the optional color argument passed)|
|screen.setColor( color )|Sets the color for subsequent drawing operations.|
|screen.setAlpha( opacity )|Sets the opacity of subsequent drawing operations, in the range [0 .. 1]|
|screen.setBlending( blending )|Sets the blending mode for subsequent drawing operations|
|screen.setLinearGradient( x1, y1, x2, y2, color1, color2 )|Sets a linear gradient for subsequent drawing operations|
|screen.setRadialGradient( x, y, radius, color1, color2 )|Sets a radial gradient for subsequent drawing operations|
|screen.setFont( font_name )|Sets the name of the font to use for subsequent text drawing operations|
|screen.setTranslation( tx, ty )|Translates the screen coordinates|
|screen.setScale( sx, sy )|Scales the screen coordinates|
|screen.setRotation( rotation )|Rotates the screen coordinates|
|screen.setDrawAnchor( x, y )|Sets the anchor (pivot) point for drawing elements. Range for x and y: [-1 .. 1]|
|screen.setDrawRotation( rotation )|Sets a rotation angle for drawing elements, around their anchor point|
|screen.setDrawScale( x, y )|Sets the drawing scale for elements, on their x-axis and y-axis|
|screen.fillRect( x, y, width, height [,color] )|Draws a filled rectangle|
|screen.fillRoundRect( x, y, width, height, roundness [,color] )|Draws a filled rounded rectangle|
|screen.fillRound( x, y, width, height [,color] )|Draws a filled round shape (ellipse or circle depending on your arguments)|
|screen.drawRect( x, y, width, height [,color] )|Draws a rectangle outline|
|screen.drawRoundRect( x, y, width, height, roundness [,color] )|Draws a rounded rectangle outline|
|screen.drawRound( x, y, width, height [,color] )|Draws a round shape outline (ellipse or circle depending on your arguments)|
|screen.drawSprite()||
|screen.drawSpritePart()||
|screen.drawImage()||
|screen.drawImagePart()||
|screen.drawMap()||
|screen.setPixelated()||
|screen.drawText()||
|screen.drawTextOutline()||
|screen.textWidth()||
|screen.setLineWidth()||
|screen.setLineDash()||
|screen.drawLine()||
|screen.drawPolygon()||
|screen.drawPolyline()||
|screen.fillPolygon()||
|screen.setCursorVisible()||
|screen.loadFont()||
|screen.isFontReady()||

### colors

|format|description|
|-|-|
|"rgb(128,160,196)"||
|"rgba(128,160,196,0.5)"||
|"#8090A0"||
|"hsl(200,50%,50%)"||
|"hsla(200,50%,50%,0.25)"||

### blending modes

||||||
|-|-|-|-|-|
|"normal"|"additive"|"source-out"|"source-atop"|"destination-over"|
|"destination-in"|"destination-out"|"destination-atop"|"lighter"|"copy"|
|"xor"|"multiply"|"screen"|"overlay"|"darken"|
|"lighten"|"color-dodge"|"color-burn"|"hard-light"|"soft-light"|
|"difference"|"exclusion"|"hue"|"saturation"|"color"|
|"luminosity"|"source-over"|"source-in"|

See https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/globalCompositeOperation

## Inputs / Control

### keyboard

|member|description|
|-|-|
|keyboard.press||
|keyboard.release||

### gamepad

||||
|-|-|-|
|gamepad.A|gamepad.B|gamepad.X|
|gamepad.Y|gamepad.LB|gamepad.RB|
|gamepad.VIEW|gamepad.MENU|gamepad.LS|
|gamepad.RS|gamepad.DPAD_UP|gamepad.DPAD_DOWN|
|gamepad.DPAD_LEFT|gamepad.DPAD_RIGHT|gamepad.LT|
|gamepad.RT|gamepad.UP|gamepad.DOWN|
|gamepad.LEFT|gamepad.RIGHT|gamepad.LEFT_STICK_UP|
|gamepad.LEFT_STICK_DOWN|gamepad.LEFT_STICK_LEFT|gamepad.LEFT_STICK_RIGHT|
|gamepad.RIGHT_STICK_UP|gamepad.RIGHT_STICK_DOWN|gamepad.RIGHT_STICK_LEFT|
|gamepad.RIGHT_STICK_RIGHT|gamepad.LEFT_STICK_ANGLE|gamepad.LEFT_STICK_AMOUNT|
|gamepad.RIGHT_STICK_ANGLE|gamepad.RIGHT_STICK_AMOUNT|

|||
|-|-|
|gamepad.press.A (B, X, Y ...)|gamepad.release.A (B, X, Y ...)|
|gamepad[0].A (B, X, Y ...)|gamepad[1].A (B, X, Y ...)|
|gamepad[2].press.A (B, X, Y ...)|gamepad[3].release.A (B, X, Y ...)|

### touch

|member|description|
|-|-|

### mouse

|member|description|
|-|-|
|mouse.x||
|mouse.y||
|mouse.pressed||
|mouse.left||
|mouse.middle||
|mouse.right||


## Assets

### asset_manager

|member|description|
|-|-|
|asset_manager.loadFont()||
|asset_manager.loadModel()||
|asset_manager.loadJSON()||
|asset_manager.loadText()||
|asset_manager.loadCSV()||


## Misc

### system

|member|description|
|-|-|
|system.time()|Returns the system time in milliseconds (time elapsed since January 1st 1970)|
|system.language|Returns the language of the user|
|system.inputs|Allows to check which input methods are available on the user's system|
|system.inputs.keyboard|Returns 1 if the user's system has a keyboard|
|system.inputs.mouse|Returns 1 if the user's system has a mouse pointer|
|system.inputs.touch|Returns 1 if the user's system has a touch screen|
|system.inputs.gamepad|Returns 1 if there is at least one plugged in, active gamepad|
|system.prompt( text, callback)|Prompts the user to enter text and calls `callback( ok, text )`|
|system.say( text )|Displays a message to the user, in a dialog box|
|system.pause()|Pauses execution. Execution can be resumed with the "play" button in the microStudio interface|
|system.exit()|Exits the program|
|system.preemptive|Set to 1 by default, can be set to 0 to make the threading system non-preemptive|
|system.threads|Holds a list of all the active threads (running or paused).|

### storage

|member|description|
|-|-|
|storage.set()||
|storage.get()||

## Images

### Create Image

|||
|-|-|
|`image = new Image( width, height )`||

### Draw on image

> Note: the default coordinates system for drawing into an image differs a lot from drawing on screen. When drawing on an image, the default unit is one pixel ; the origin is set to the upper left corner of the image. The y-axis is oriented downwards.
>
> If you wish to create an image preconfigured with the centered, y-axis up coordinate system, you can do so by adding `true` as third parameter to the Image constructor:
> ```
> image = new Image( width, height , true )
> ```

|member|description|
|-|-|
|image.width|Width of the image in pixels|
|image.height|Height of the image in pixels|
|image.clear( [color] )|Clears the image|
|image.setRGB( x, y, r, g, b)|Sets pixel color|
|image.setRGBA( x, y, r, g, b, a)|Sets pixel color and opacity|
|image.getRGB( x, y [,result])|Returns pixel color as an object with R, G and B components|
|image.getRGBA( x, y [,result])|Returns pixel color as an object with R, G, B and A components|
|image.setColor( color )|Sets the color for subsequent drawing operations.|
|image.setAlpha( opacity )|Sets the opacity of subsequent drawing operations, in the range [0 .. 1]|
|image.setBlending( blending )|Sets the blending mode for subsequent drawing operations|
|image.setLinearGradient( x1, y1, x2, y2, color1, color2 )|Sets a linear gradient for subsequent drawing operations|
|image.setRadialGradient( x, y, radius, color1, color2 )|Sets a radial gradient for subsequent drawing operations|
|image.setFont( font_name )|Sets the name of the font to use for subsequent text drawing operations|
|image.setTranslation( tx, ty )|Translates the image coordinates|
|image.setScale( sx, sy )|Scales the image coordinates|
|image.setRotation( rotation )|Rotates the image coordinates|
|image.setDrawAnchor( x, y )|Sets the anchor (pivot) point for drawing elements. Range for x and y: [-1 .. 1]|
|image.setDrawRotation( rotation )|Sets a rotation angle for drawing elements, around their anchor point|
|image.setDrawScale( x, y )|Sets the drawing scale for elements, on their x-axis and y-axis|
|image.fillRect( x, y, width, height [,color] )|Draws a filled rectangle|
|image.fillRoundRect( x, y, width, height, roundness [,color] )|Draws a filled rounded rectangle|
|image.fillRound( x, y, width, height [,color] )|Draws a filled round shape (ellipse or circle depending on your arguments)|
|image.drawRect( x, y, width, height [,color] )|Draws a rectangle outline|
|image.drawRoundRect( x, y, width, height, roundness [,color] )|Draws a rounded rectangle outline|
|image.drawRound( x, y, width, height [,color] )|Draws a round shape outline (ellipse or circle depending on your arguments)|
|image.drawSprite( sprite, x, y, width, height )||
|image.drawSpritePart( sprite, part_x, part_y, part_width, part_height, x, y, width, height)||
|image.drawImage( img, x, y, width, height )||
|image.drawImagePart( img, part_x, part_y, part_width, part_height, x, y, width, height)||
|image.drawMap()||
|image.setPixelated( pixelated )||
|image.drawText()||
|image.drawTextOutline()||
|image.textWidth()||
|image.setLineWidth()||
|image.setLineDash()||
|image.drawLine()||
|image.drawPolygon()||
|image.drawPolyline()||
|image.fillPolygon()||

### Save image

|||
|-|-|
|system.file.save( image, name [,format [, quality ]])|Saves the image to the PC. Format can be set to "png" or "jpg" and quality (jpg only) in the range [0 .. 1]|


## Sprites

### Create and modify

|||
|-|-|
|sprite = sprites["icon"]|Default global object `sprites` retains all project sprites|
|sprite.fps = 10|Change the animation speed in case of an animated sprite|
|sprite.setFrame(0)|Sets the current animation frame|
|image = sprite.frames[0]|Get the `Image` object of the first (or only) sprite frame|
|sprite.frames.push( image )|Add a new frame to this sprite|

## Sounds




### beeps

|member|description|
|-|-|
|audio.beep()||
|audio.cancelBeeps()||

### play sounds

|member|description|
|-|-|
|sound = audio.playSound( "mysound" )|Starts playing the sound "mysound" and returns a controller object|

#### control sound playback

|member|description|
|-|-|
|sound.setVolume( volume )||
|sound.setPitch( pitch )||
|sound.setPan( pan )||
|sound.stop()||

### play music

|member|description|
|-|-|
|music = audio.playMusic( "mymusic" )|Starts playing the music "mymusic" and returns a controller object|

#### control music playback

|member|description|
|-|-|
|music.setVolume( volume )||
|music.stop()||
|music.play()||
|music.getDuration()||
|music.getPosition()||
|music.setPosition( position )||


### create Sound

|||
|-|-|
|sound = new Sound( channels, length, sampleRate )|Creates a sound object|
|sound.write( channel, index, value )|Writes sample data|
|sound.read( channel, index )|Reads sample data|
|sound.play( [ volume, pitch, pan, loop ])||
|system.file.save( sound, name )|Saves the sound to the user's PC|
