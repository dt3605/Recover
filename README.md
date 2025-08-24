📸 Recover

Recover JPEG images from a forensic memory card image!

🎯 Problem

Deleted photos on digital cameras often remain in memory even if the camera marks the space as free. Your task is to write a program that scans a forensic image of a memory card and recovers all JPEGs.

🧠 Background

JPEGs have a distinct signature:
First three bytes: 0xff 0xd8 0xff
Fourth byte: 0xe0–0xef (first four bits 1110)
Digital cameras store images in 512-byte blocks. Each JPEG is stored contiguously and may span multiple blocks. Your program must detect these signatures to recover images.

📝 Specification

Your program must:

Be named recover.c in a folder called recover.
Accept exactly one command-line argument: the forensic image filename.
Print a usage message and return 1 if the argument count is incorrect.
Print an error message and return 1 if the file cannot be opened.
Recover JPEGs in the current directory as ###.jpg, starting from 000.jpg.
Properly manage memory (no leaks if using malloc).

💡 Hints

Use a 512-byte buffer: uint8_t buffer[512];
Check the first four bytes of each block for the JPEG signature.
Track whether a JPEG file is currently open; close it before opening a new one.
Use sprintf(filename, "%03d.jpg", count); to name output files.

🚀 Example Usage
$ make recover
$ ./recover card.raw


Outputs files like:

000.jpg
001.jpg
002.jpg
...

Project made by Davi Teodor - for CS50x course
