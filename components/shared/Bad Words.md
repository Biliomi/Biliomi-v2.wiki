Some components take user input. For instance with user titles and Tamagotchi names.<br>
There will always be that one person that thinks it's funny to call a Tamagotchi some profane name.<br>

The bad words list is an effort to minimize this.<br>
User input is compared agains a list of words.
if the input contains words from this list Biliomi will
notify the caller that the input contains profanity and the user should try a different input.

The list of words can usualy be found in `./config/modules/badwords.yml`.<br>
It will be prepopulated with the most common profanity. Add as many as you like.
