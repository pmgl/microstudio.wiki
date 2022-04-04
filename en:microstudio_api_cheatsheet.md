# microStudio core API cheatsheet
 
## screen
 
|member|description|
|-|-|
|**screen.width**||
|**screen.height**||
|**screen.clear**()||
|**screen.setColor**()||
|**screen.setAlpha**()||
|**screen.setBlending**()||
|**screen.setLinearGradient**()||
|**screen.setRadialGradient**()||
|**screen.setFont**()||
|**screen.setTranslation**()||
|**screen.setScale**()||
|**screen.setRotation**()||
|**screen.setDrawAnchor**()||
|**screen.setDrawRotation**()||
|**screen.setDrawScale**()||
|**screen.fillRect**()||
|**screen.fillRoundRect**()||
|**screen.fillRound**()||
|**screen.drawRect**()||
|**screen.drawRoundRect**()||
|**screen.drawRound**()||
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
|**sound.setVolume( volume )**()||
|**sound.setPitch( pitch )**()||
|**sound.setPan( pan )**()||
|**sound.stop()**()||

## music

|member|description|
|-|-|
|**music.setVolume( volume )**()||
|**music.stop()**()||
|**music.play()**()||
|**music.getDuration()**()||
|**music.getPosition()**()||
|**music.setPosition( position )**()||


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
