# NVDA using MinTTY (or WSLTerminal)

TODO: find or implement "find (again) pattern in screen and move review cursor"

## Useful NVDA functions in the terminal
Most functions revolve around using the key pad and various modifier keys to provide a fairly logical grid of functionality.  You must hae the NumLock on for these to work.  I highly recommend that some effort be exerted to learn these hotkeys and their function as they will build up a skill set of quick and confident navigation of text.
Focus: review cursor movement on current navigator object
### Line by line reading, top numbered row of the key pad, 

|Key Pad| modifier: none |
|---|---|
|7| previous line |
|8| current line |
|9| next line |

Modifier: SHIFT
7, top line
9, last line


Word by Word reading, middle numbered row of key pad
modifier: none
4, previous word
5, currentword
6, next word

Character by Character reading, last numbered row on key pad
modifier: none
1, previous character
2, current character
3, next character

Modifier: SHIFT
1, first character of currentline
3, last character of current line

## The Strategies
Assumption: Using a shell and most line oriented programs(e.g., ls, grep, cut, etc.)

Strategy: Handling  the pager

As NVDA lacks any "find in screen functionality for terminals, we improv and leverage the features of the pager program called less.  It is quite commonly the default and you have likely been using it on any OSS UNIX-like system in recent times.

If you can predict or know ways to target the area of interest in your output within the less pager.  then we can search for text and have high confidence it will be on or very near the top of the screen.  Sadly when the output is less than a full screen, this will not work.

Step 1: run command and pipe its output into less (if needed)
Step 2: type / and then your pattern, press ENTER
Step 3: move review cursor to top line
Step 4:will be on this line when more than a screen full has been buffered

Example: man ls
To practice, search for --all and notice the option description starts on the top line

