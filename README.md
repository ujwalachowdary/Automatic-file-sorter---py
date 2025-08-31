Automatic File Sorter
A simple Python script that automatically organizes files into folders based on their type.

Features
Creates folders for different file types (CSV, TXT, Images).
Moves files into their respective folders.
Prevents duplicate moves by checking file existence.
Easy to use and lightweight.

How It Works:
Specify the path to the folder you want to organize.
The script checks all files in that folder.
It creates subfolders (csv.files, txt.files, image.files) if they don’t already exist.
It moves each file into the correct subfolder based on its extension.



Example:
Before running:

C:\python tut\  
    data.csv  
    notes.txt  
    picture.jpg  


After running:

C:\python tut\  
    csv.files\data.csv  
    txt.files\notes.txt  
    image.files\picture.jpg  


Allow custom folder structures.

Include logging for moved files.
