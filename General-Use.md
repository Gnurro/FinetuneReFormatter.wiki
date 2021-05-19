# General Use and Common GUI for All Modes
To run the FinetuneReFormatter GUI, execute baseGUI.py with your Python interpreter.
## Intro Screen
Open a file or go to TokenExplorer mode.
## Top Menu
### File
Loading and saving of files and exiting the GUI. (Hotkeys/Shortcuts not tested yet.)  
Currently supported file types and corresponding modes:
- UTF-8 plaintext .txt - SourceInspector, InitialPrep
- ChunkFile .json - ChunkStack, ChunkCombiner
  
Warning: Saving will overwrite the opened file without warning!
### Mode
Mode selection to switch between modes. Options depend on type of the currently opened file.