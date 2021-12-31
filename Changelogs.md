## Changelog Version 1.3.0 ##
* Added .hangman command to play Hangman against Blitzcrank, future implementation with players possible
* Changed command prefix from ! to . to help with overlapping commands with other bots
* Patched security vulnerabilities with outdated libraries

## Changelog Version 1.2.0 ##
* Added the !sus command, based off of Among Us. Blitzcrank will tell you whether something is sus or not, with reasoning
* Added the !ttt command, which allows users to play Tic-tac-toe against each other in Discord! Sub-commands include !ttt join, !ttt leave, !ttt <num>
* Began implementing an organization structure that would allow for other Discord games to be possible in the future
* Bug fixes

## Version 1.1.1 ##
* Updated bot for hosting on the cloud so Blitzcrank is available more often!
* Improved bot info security
* Updated README installation file to accurately reflect changes

## Version 1.1.0 ##
* Changed the !dice command to allow multiple dice to be rolled at once
* Changed the !pick command to be able to pick between more than 2 options
* Added help options for all commands that can be accessed with !&gt;command&lt; help
* Added fallback for invalid commands
* Updated the !commands command to be more descriptive
* Added a random meme generator
* Added an easter egg (Shhh it's a secret!)
* Bug fixes

## Version 1.0.1 ##
* Changed the organization of the bot to use a Command Handler instead of a super long index.js file
* Added the *!info purpose* and *!info wiki* commands
* Fixed security concern with the bot token
* Changed the *!dice* command to accept a parameter for the number of sides on the dice
* Added the *!changelog* command

## Version 1.0.0 ##
* Initial project version
* Implemented *!8ball*, *!chance*, *!choice*, *!commands*, *!dice*, *!info &lt;version or author&gt;*, *!insult*, *!pick*, *!ping*, and *!poll* commands