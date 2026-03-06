Doom Eternal Sound Ripper by other1 #6554.
Can do:
- extract sounds from game sound archives (.snd) preserving their IDs.
- convert WEMs
- 'rename' sounds by structuring and grouping sounds into folder by events, states and switches using them

NOTES:
1. Original sound names cannot be restored so it's the best you can get.
2. Events using multiple sounds, so you may encounter same files in different folders or sounds that looks like have no place here at all but it is somehow used by this event.
3. All folders have this structure {internal path to event in wwise project + event name + [switch/state group names and switch/state names] + sound ID}.
4. Updates and DLCs for game may brake this program.
5. Different language VO has same sound IDs, so extracting all of them in one folder will overwrite each other.
6. Banks MIGHT use sounds from .snd files other than their corresponding (e.g. sfx.pck and sfx.snd), so to have more precise structure when renaming you might need to use all .pcks at once, but this is less likely.

Used third-party software:
- ww2ogg by hcs64 (https://github.com.cnpmjs.org/hcs64/ww2ogg)
ww2ogg.exe
packed_codebooks_aoTuV_603.bin
- revorb by ???
revorb.exe
- wwise_ima_adpcm by ???
wwise_ima_adpcm.exe

Usage:
You must use this program in console (CMD/PowerShell). You can do it by:
- opening it and typing full path to DESR.exe
- opening it and do 'cd {path to directory containing DESR.exe}' and then using 'DESR.exe' from there
- shift + right clicking in empty space in folder with DESR.exe and selecting 'Open PowerShell window here'

Also, you can drag'n'drop files and folders to console instead of writing path to it.

Parameters:
input - path to file or directory. You can add multiple paths, separating them with space
-e (--extract) - add this if you want to extract files from .snd archives from 'input_path' to 'output_path'
-c (--convert) - add this if you want to convert WEMs to OGGs. Looks for sounds in 'output_path' if used with extract, otherwise in 'input_path'
-r (--rename) - add this if you want to make folders and move sounds to group them. Looks for sounds in 'output_path' if used with extract, otherwise in 'input_path'
-o - path to output directory
-m - path to soundmetadata.bin. Used for renaming, if omitted - if used with extract looks in 'input_path' otherwise in program directory
-b - path to .pck and .bnk files. Used for renaming, if omitted - if used with extract looks in 'input_path' otherwise in program directory

Examples:
For examples folder with .snd, .pck and soundmetadata.bin files will be {sounds folder}
In real cases it must be something like this {path to game}\base\sound\soundbanks\pc
Output folder will be {output folder}
In this examples viewed different cases, you can combine some of them to your needs.

1. I want to extract every sounds (event multiple language voiceovers (see note #5)), convert them and rename.

DESR.exe -e -c -r {sounds folder} -o {output folder}

In this case, -m and -b not needed, because -r used with -e and .pck and soundmetadata.bin is in same folder as .snd in {sounds folder}

2. I want to extract only SFX and music sounds and rename them.

DESR.exe -e {sounds folder}\sfx.snd {sounds folder}\music.snd -o {output folder} -b {sounds folder}\sfx.pck {sounds folder}\mus.pck

In this case only corresponding .pck files are specified to speed up process (see note #6). Also, multiple files can be passed to -i and -b.

3. I have extracted sounds, now I want to convert them

DESR.exe -c {output folder}

In this case, output folder passed as input because -c is used without -e, so -o is not required

4. I have extracted sounds, now I want to rename them, using EVERY bnk

DESR.exe -r {output_path} -m {sounds folder}\soundmetadata.bin -b {sounds folder}

In this case, -m and -b is required, because -r is used without -e.

5. Same as #4, but using selected bnks (pcks)

DESR.exe -r {output_path} -m {sounds folder}\soundmetadata.bin -b {sounds folder}\sfx.pck {sounds folder}\mus.pck

What's the difference? If in your output path extracted sounds not from every sound but from, for example, music.snd, then to speed up program you specify corresponding .pck file instead of using every of them (See note #6).