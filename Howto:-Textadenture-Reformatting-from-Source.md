This is intended to become a full walkthrough on how to turn any text into well-formatted textadventure data using FinetuneReFormatter.
# textadventure Format
Format specification and standards.  
Textadventure text *must* contain player inputs separated by newlines, and marked with a character at the beginning of the line, which traditionally is > .  
This is how it should look (roughly):  
<pre>You are a wizard looking for a familiar.
> You read a book about types of familiars.
The book contains descriptions of typical familiars: Cats, ravens, toads and owls, but also more exotic familiars.
> You look up the more exotic familiars in the book.
There are chapters about salamanders, imps and aether wyrms.
> You read about aether wyrms.
Aether wyrms are small, dragonlike lizards with short wings. They are about as intelligent as a housecat, but fiercely loyal to their owners. They have low-level magical powers, making them a favorite for wizards who want a truly magical companion.</pre>
#### Tokens
Input and source text sections, collectively called 'chunks', should have a certain number of tokens each, lying between certain thresholds to fit with the implementation that will eventually use the finetuned model.  
For NovelAI, this is currently around 40 tokens for source text chunks. This value will be used in preparing ChunkFiles later.
#### Perspective and Tense
The traditional person perspective is second person (abbreviated as 2ndP), but third person (abbreviated as 3rdP) is also viable. Most player inputs should begin with either the second person pronoun 'You', or, for 3rdP texts, with the name of the acting character.  
The traditional tense is present tense. Player inputs (actions) and game/AI outputs (results) are 'happening right now'. In terms of style, this is intended to allow for better player agency and to avoid the impression of actions and results 'having already happened', as past tense would suggest, while leaving the results open. Future tense might suggest a degree of predictability that would be unfitting for an adventure.  
Past tense *can* be viable, but is better used for background information, and can help separate it from 'what's currently happening'.
# Picking Good Source Texts
What to look for when selecting texts to reformat, and which texts are easier to reformat.  
#### CYOA
CYOA texts are good as a base, as they usually already are in 2ndP and present tense. However, choices have to be pruned from the data, and a certain path through the choices should be chosen to be used as the source. Player inputs still have to be inserted, as choices are usually too far apart for textadventure.
#### Traditional Text Adventure Texts
These are often already in a fitting style, but usually lack player inputs. Some available sources have possible actions with the descriptive text, and adapting those into training data is as easy as picking one and using it as player input.
#### Adventure Logs
Logs from traditional text adventures and *other, more modern sources* can usually be adapted easily, if not used outright - given they are written well.
#### Narrative Prose
Reformatting from prose may take more effort than using sources mentioned above, but is the only way to incorporate classic literature and the like into a textadventure dataset. Since it takes the most extensive amount of editing, this will be the type of source data used for this how-to.  
Other source types and their handling might be added in the future. (Might add examples of handling them along with the narrative prose examples to follow below.)
# Inspection and Initial Preparation
How to use the SourceInspector and InitialPrep modes to clean a source text and turn it into a ChunkFile.  
(Large parts of this section will also be viable for the preparation of other source texts to be used for finetuning. Common source formatting issues will be handled here.)  
#### Opening A Source File
Upon starting FinetuneReFormatter, the introduction screen will be shown:  
![Introduction Screen](https://github.com/Gnurro/FinetuneReFormatter/blob/development/Docs/IntroScreen_view.jpg)  
Click the [Open File] button and select the source text file to be worked on.  
Source text files must be UTF-8 paintext files with the `.txt` file extension.  
(Conversion from other plaintext encodings to UTF-8 is planned for upcoming versions.)  
Once the file is successfully loaded, its name will be shown in the window title.  
The file will then be opened and FinetuneReFormatter will display it in SourceInspector mode.
### SourceInspector Mode
For this HowTo, the first chapter of Moby Dick will be used. For this purpose, it was simply copied from the Project Gutenberg version and pasted into a separate UTF-8 plaintext file using a text editor (NotePad++, but most text editors will work).  
This is how the raw text looks in SourceInspector mode:  
![Raw Chapter 1 of Moby Dick in SourceInspector Mode](https://github.com/Gnurro/FinetuneReFormatter/blob/development/Docs/SourceInspector_HowTo_MDch1raw.jpg)  
(WIP)
# Making It Flow: Using ChunkStack Mode
(How to use the ChunkStack mode to create a good context flow, what to take care of when editing chunks and anticipating player inputs.)
# Combining Chunks and the Finished Product
(How to check the resulting textadventure-formatted texts, and how to assess other texts in the format.)