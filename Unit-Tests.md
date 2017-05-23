## External input
Testing functionality that either fully or partially relies on external inputs (users) that does not explicitly return is not possible without mocking both the inputs, and the environment for the inputs. 
Our soloution is to refactor* functions like these. 
_*replacing bot.say("x") with return statements._
### Environment
The environment for testing these functions is set up in the same manner as the original code, defining and checking if the calling user is an owner, and whether the command is valid or not. 


The implementation of the refactored functions can be found in [commandsRefactored.py](https://github.com/Cmoen11/BuffBot/blob/master/BuffBot/unitTests/commandsRefactored.py), while the unit tests themselves, can be found in [commandsUnitTests.py](https://github.com/Cmoen11/BuffBot/blob/master/BuffBot/unitTests/commandsUnitTests.py)




## Database 
The setUp() function clears the relevant table, to avoid conflicts while testing. Then the function inserts a row in the into the table restricted games which will be used in the actual unit test.
The actual test simply compares the value inserted in setUp(), with a specified game title.  

The implemenation of the unit tests for the database functions, can be found in [dbUnitTests.py](https://github.com/Cmoen11/BuffBot/blob/master/BuffBot/dbUnitTest.py)

Currently this file contains extensive unittests for flag_gaming_channel, flagged_games, and test_get_rich_users. 