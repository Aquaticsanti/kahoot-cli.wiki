The list of exceptions raised by Kahoot-CLI.
# InvalidPinError
Exception raised when the provided pin did not correspond to any current game, or link provided is not a link to kahoot.it.

Raised by:
* JoinGame()

# InvalidNameError
Exception raised when the provided nickname was deemed invalid. This can be due to 3 reasons:
* The nickname was empty (This does not apply if a random name generator is used.)
* The nickname was longer than 15 characters.
* The nickname was taken.

Raised by:
* SetNickname()

# InvalidFunctionUsage
Exception raised when a function was improperly used. Example: Using Namerator() (random name generator) in the middle of a question.

Raised by:
* SetNickname() If the function was called without being able to set a nickname
* Namerator() If the function was called without a random name generator being present
* TwoAuth() If the function was called without 2FA being needed / If the provided code is invalid (not wrong, invalid, see TwoAuth())
* GetQuestion() If the function was called without a question present
* AnswerQuestion() If the function was called without a question present / Type of argument was invalid (see AnswerQuestion())
* GetResult() If the function was called with no results to show
* GetLeaderboardPos() If the function was called with no results to show (and therefore no leaderboard)
* GetPoints() If the function was called outside a game
* GetFinalRanking() If the function was called while the game is running (and it is not showing the final ranks)

# NameratorError
Errors related to the random name generator function. These can be:
* You haven't rolled at least once
* You have zero rolls left

Raised by:
* Namerator()
