Sound (Juan):
The goal regarding sound was to include a background song for the scavenger hunt.
The sound had to be made using Sonic Pi, a coding environment focused around musical creation. With Sonic Pi, a function represents a note, and pieces can be played through loops. It was obvious what to do. The Sonic Pi code chosen to be the future theme song for the miniworld was a translation of the chorus piece for “Que tengo que hacer?” by Daddy Yankee. 
The next step was actually playing the sound. 
 
Two different approaches were tried, and even if neither of them worked, it served as guidance and insight as to the functioning and usage of the Raspberry Pi and miniworld. The first such approach was using the module playsound. This module is not pre built in Raspberry Pi so it has to be downloaded on the terminal. After trying it using the command “playsound” and linking the file path, it continually gave errors when trying to run the code.

The last thing tried was the module pygama. Pygame comes pre-built, and doesn’t need installing. For testing if it worked the actual file linked was not the official theme seong but a cumbia style rendition of the same piece. This is the code used: 

import pygame 
pygame.mixer.init() 
pygame.mixer.music.load("que_tengo_que_hacer.mp3") 
pygame.mixer.music.play()

It worked on Thonny directly, but when put into the miniworld is gave several erors. These two errors were about a module called pyobject that was not installed in the Raspeberry Pi (it “wasn’t installed” either after installing it) and also about there not being an audio device. After research in online forums, installing a series of libraries called libSDL-1_2, libSDL_devel, libSDL_image-1_2, libSDL_mixer-1_2, and libSDL_ttf-2 seemed a plausible solution. However, this proved futile in solving the issue, having downloaded them both individually and with the code: sudo apt-get install libsdl1.2-dev libsdl-image1.2 libsdl-mixer1.2 libsdl-ttf2.

This is the last thing tried to solve  the issue. After a talk with Anne Marie, the solution proved to have been the playsound module all along. The fix was to make the program wait 0.5 seconds.

