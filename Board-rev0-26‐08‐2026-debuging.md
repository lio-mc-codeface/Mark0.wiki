Ok so with some debuging programing i got the mic and mpr 121 to work, should be in the folder debuging but i cant seem to find that folder so dono what happened there.

Here are the changes that ive needed to make so far:
Hardware:
The 3v3 on the mpr121 wasnt conected as i had an old net named VCC, i routed the 3v3: (the trace going from the mpr121 to the mic was already there, the trace going to the line out is what i added)
<img width="791" height="473" alt="image" src="https://github.com/user-attachments/assets/a305326f-a01d-485a-a9d5-ec9e027a4c87" />

The max-amp didnt have 3v3 hooked up onto the SD pin, that was nesasairy for it to work, so i added that and have yet to solder it onto the proto but have tested it
<img width="746" height="447" alt="image" src="https://github.com/user-attachments/assets/dca38e95-7568-4046-9a81-308a050e14bb" />


Code (specific to the board)
As the microphone L/R pin now has 3v3 on it instead of GND it chages the code from:
.channel_format = I2S_CHANNEL_FMT_ONLY_RIGHT, //mems mice has 3v3 on pin l/r AND I2S_CHANNEL_FMT_RIGHT_LEFT WORKED WITH THAT

I havent tested the recording so that needs checkign with the coment above. as it is stil set to only right.

I did see aal screens work 0nce after soldering the ground pin of the switch to the ground of the st77xx screen as there was high omaage between those. I also soldered the changes noted abouty the hardware above. The sound worked the max outputed normal sound when the swich was turned on, asin in the down position, see pcb layout. Lio 18-9-2026

