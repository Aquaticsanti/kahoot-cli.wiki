The list of functions you can use in Kahoot-CLI! All of these functions reside in the KahootClient Class, so be sure to create a KahootClient Object before attempting to use any of these.
# self.JoinGame(self, pin)
The joining function. Creates the chrome driver, joins a game, and waits for a nickname.

It also sets the language to english. Not important, just thought you should know :D
## Args:
* pin (int | str): The pin to the corresponding game. This can also be the invite URL.
    
## Raises:
* InvalidPinError: If the provided link/pin was not valid, or it did not lead to a valid session.

## Returns:
* str: "ok" if the pin was correct, and the client is currently waiting for a nickname

Note: It can also return "namerator" if a name generator is present.

# self.SetNickname(self, nickname)
Sets the nickname. This can only be used if JoinGame() was successful and no name generator is present

## Args:
* nickname (str): The desired nickname

## Raises:
* InvalidFunctionUsage: If this function was called without being able to set a nickname
* InvalidNameError: If the provided nickname is invalid (see [InvalidNameError](https://github.com/Aquaticsanti/kahoot-cli/wiki/Exceptions#invalidfunctionusage)).

## Returns:
* str: Basically a status code. It'll return **"ok"** if the nickname was valid, **"twoauth"** if 2FA is needed, **"started"** if the game joined has already started, and if the name was changed, it'll return the new name.
> [!Note]
> About name changing: 
> Kahoot automatically changes names that are inappropriate (usually names that are offensive or contain swear words). This client does the best it can to alert you.

# self.Namerator(self, roll, keep)
A function to interact with the random name generator, if there's one

## Args:
* roll (bool, optional): If it should roll a new nickname. Defaults to False.
* keep (bool, optional): If it should select the current nickname. Defaults to False.

Note: These arguments are **exclusive**, meaning they cannot be used with each other.

## Raises:
* InvalidFunctionUsage: If this function was called without a name generator present, or both arguments are used.
* NameratorError: Errors related to the random name generator (see [NameratorError](https://github.com/Aquaticsanti/kahoot-cli/wiki/Exceptions#nameratorerror)).

## Returns:
* str: The current nickname.
* Note: This will also be returned if "keep" is True.

Note:
This function keeps track of the remaining rolls by itself. You can access this by using "self.namerator_spins" You have a total of 3 rolls.

# self.TwoAuth(self, order)
A function to interact with the 2FA stage, if there is one.

## Args:
* order (list): A 4 item list, containing the code. The code should be:
  * "b" for blue
  * "r" for red
  * "g" for green
  * "y" for yellow.

> [!Note]
> Case insentitive.

## Raises:
* InvalidFunctionUsage: If function was called without a random name generator, or "order" doesn't follow the ettiquete above.

## Returns:
* bool: Returns "True" if the code was correct, and "False" if it wasn't.

# self.ClientState(self, fast)
Returns where the client is (a question, podium, results, etc.). Note: The function waits 1 second before returning. This is to account for loading times. (This can be skipped by setting fast to True)

## Args:
* fast (bool): If the function should or should not wait 1 second to account for loading times. Defaults to False.
## Returns:
* str: Returns:
  * "Quiz" if in a question
  * "Start" if the game is just starting
  * "Res" if it's on the result page (of a question)
  * "End" if it's in the end of the game
  * "Wait" if it's on the question loading screen
  * "Lobby" if the game hasn't started yet
  * "Out" if you've been kicked out
  * "TwoAuth" if 2FA is required
  * "Namerator" if there's a random name generator present

# self.GetQuestion(self)
Returns the current question type, title, number, and options, if possible.

## Raises:
* InvalidFunctionUsage: If function was called outside a question

## Returns:
* list: A list of ["the question type", "the question title", question number (as an int), "top left answer", "top right answer", "bottom left answer", "bottom right answer"]
  The question types are:
    * "Quiz" for a regular quiz
    * "Multi" for a multiple choice quiz
    * "TorF" for a True or False quiz (This is separated from "Quiz" because in True or False, red and blue are swapped)

>[!Note]
> If the host hid the options to users, it'll return ["the question type", "", question number (as an int), "Red triangle", "Blue diamond", "Yellow circle", "Green square"]
> If it's a true or false question (with the answers hidden to users) it'll return ["(true or false)", ""question number (as an int), "Blue diamond", "Red triangle"]

# self.AnswerQuestion(self, options)
Answers the current question.

## Args:
* options (int | list): The index of the desired response, or a list in the case of multiple choice questions.
  0 for top right, 1 for top left, 2 for bottom right, and 3 for bottom left.
>[!Note]
>For a regular quiz or true or false quiz, an interger is required. On the other hand, a multiple choice quiz requires a list, even if it's for one element.

## Raises:
* InvalidFunctionUsage: If the function was called outside a question, or the question was called incorrectly (for example, a list for a single choice question)

# self.GetResult(self)
Checks the result of the latest question, and returns the result and points (if possible).

## Raises:
* InvalidFunctionUsage: If the function was called outside the results page.

## Returns:
* str|list: If you haven't won, it'll return a string. It will be either:
  * "Lose" (if you've lost)
  * "NoTime" (if you ran out of time)

  However, if you have won, it will return a list, containing: ["Win", "+(the amount of points you've gained)"]
  (If it's partially correct, it'll return ["(correct)/(total)", "+(the amount of points you gained"])

# self.GetLeaderboardPos(self)
Returns the current leaderboard rank, and nemesis (if possible)

## Raises:
* InvalidFunctionUsage: Raised when this function was called outside the results page.

## Returns:
* list: If the user is not in the podium, it'll return [(position as int), "x points behind nemesis"]. If the user IS in the podium, it'll return ["Podium"]

# self.GetPoints(self)
Returns the total amount of points. _(For returning the point increment, see GetResult())_

## Raises:
* InvalidFunctionUsage: If this function was called outside a game.

## Returns:
* int: The total amount of points.

# self.GetFinalRanking(self)
Returns the final ranking, as an interger.
* If the position is not in the podium, it will return a number from 4 to the total amount of players (inclusive)
* If the position is in the podium, but hasn't been shown yet it'll return 0.
* If the position is in the podium, and has been shown, it'll return a number from 1 to 3 (inclusive)

## Raises:
* InvalidFunctionUsage: If the function was called outside the ranking phase

## Returns:
* int: The ranking.
