# InitialPrep mode
View text statistics, calculate token distribution, export sentences, apply miscellaneous small tweaks and fixes to text and create ChunkFiles.
## Stats
Basic text statistics are calculated immediatly, but more complicated calculations are done on demand by clicking the buttons at the top. This is to avoid unresponsiveness when large texts are analysed.
### Text Stats
Click the [Tokenize data] button to calculate number of tokens and number of unique tokens. This can take a while for large texts.
### Token Distribution
Once the data has been tokenized, click the [Calculate token distribution] button to see the most common tokens in the text.
### Sentence File Export
Use this to export a JSON array containing the text separated into single sentences. Saves to the directory containing the currently opened file.  
Warning: This will currently overwrite existing 'sentence file' without any warning!  
(File selection dialog planned for upcoming versions.)
## Chunking
Set chunk parameters, placeholder chunk inserts, create chunks and export as ChunkFile.  
(Documentation of specifics will be added here later.)  
Warning: This will currently overwrite existing ChunkFile without any warning!  
## Miscellaneous Tweaks And Fixes
[Remove spaces at line ends] button: Removes all space characters from the end of lines by replacing ` \n` with `\n`.