# How Program.cs works

This program is a number guessing game played in the terminal. Each game chooses a random whole number from 1 to 100. The player has three valid guesses to find it, receives high-or-low feedback, and can play again afterward.

The explanations follow the code from top to bottom. Think of a variable as a labelled box that holds a value.

## Welcoming the player and starting a game

```csharp
Console.WriteLine("Welcome to the number guessing game!");

string playAgain;

do
{
    Console.WriteLine("Guess a number from 1 to 100. Type in your guess in the terminal.");
```

`Console` lets the program communicate through the terminal. `WriteLine` displays text and moves the cursor to a new line. Quotation marks surround text, and a semicolon marks the end of each instruction.

`string` means text. The `playAgain` variable will hold the player's answer at the end of a game. It is declared outside the outer loop so the loop condition can check it.

`do` starts a loop: a group of instructions that can repeat. Its body is between braces `{ }`, and its `while` condition appears near the end of the program. A `do` loop runs its body at least once. This outer loop runs one game each time through.

## Preparing the numbers

```csharp
Random rng = new Random();
int secretNumber = rng.Next(1, 101);

int userInput;
int guessCount = 0;
```

`Random` provides random numbers. `new Random()` creates a random-number generator, stored in `rng`. `rng.Next(1, 101)` selects an integer from 1 up to, but not including, 101. The secret number can therefore be any number from 1 through 100, including both endpoints. A new number is chosen for each game.

`int` means a variable holds a whole number, such as 7, 42, or -3. `secretNumber` holds the answer. `userInput` will hold a converted guess, and `guessCount` starts at 0 for each game. The `=` assigns a value to a variable.

`userInput` is declared before the guessing loop, so it can also be checked after the loop. `TryParse` assigns it before the program compares it.

## Starting a guess

```csharp
do
{
    if (guessCount == 2)
    {
        Console.WriteLine(
            "You've guessed 2 times. You have one last guess before the game ends."
        );
    }

    Console.Write("Enter your guess number:");
```

This inner `do` loop handles guesses within one game. When `guessCount == 2`, the player has used two valid guesses, so the program prints a warning before the next prompt. `==` compares two values for equality; a single `=` assigns a value. The warning can appear again if the player then enters invalid or out-of-range input, because those entries do not increase the count.

`Console.Write` displays the prompt without moving to a new line, so the player can type beside it.

## Reading and converting input

```csharp
string? input = Console.ReadLine();
if (!int.TryParse(input, out userInput))
{
    Console.WriteLine($"Your guess '{input}' is not a valid integer.");
    continue;
}
```

`Console.ReadLine()` reads the text the player enters. `string?` allows `input` to hold `null`, meaning there is no text value. `ReadLine()` can return `null` when the input stream ends; pressing Enter without typing produces an empty string instead.

`int.TryParse(input, out userInput)` tries to convert the text to an `int`. If it succeeds, it stores the number in `userInput` and returns `true`. If it fails, it stores 0 and returns `false`. For example, `"25"` succeeds, while `"hello"`, `"2.5"`, an empty string, and numbers outside the `int` range fail.

`if` runs its block when its condition is true. `!` reverses the result, so the error block runs when conversion fails. The `$` enables string interpolation: `{input}` inserts the original text into the message.

`continue` skips the rest of the current loop body and goes to the `while` condition. After a failed conversion, `userInput` is 0, which cannot match the secret number. Since the count has not increased, the loop repeats. Invalid text does not use a guess.

## Counting and checking guesses

```csharp
if (userInput >= 1 && userInput <= 100)
{
    ++guessCount;
}
Console.WriteLine($"You typed: {userInput}");
```

`>=` means “greater than or equal to,” `<=` means “less than or equal to,” and `&&` means both conditions must be true. Only a number from 1 through 100 increases the count. `++guessCount` adds one to it, including when the guess is correct. Every successfully parsed integer is displayed, even if it is outside the allowed range.

```csharp
if (userInput < 1)
{
    Console.WriteLine(
        "Your guess number is less than 1 and not within the 1 to 100 number range"
    );
}
else if (userInput > 100)
{
    Console.WriteLine(
        "Your guess number is over 100 and not within the 1 to 100 number range"
    );
}
else if (userInput > secretNumber)
{
    Console.WriteLine("Your guess number is too high.");
}
else if (userInput < secretNumber)
{
    Console.WriteLine("Your guess number is too low.");
}
```

The program checks this chain in order and runs the first matching block. `else if` means “if the earlier checks did not match, try this check.” `<` means “less than” and `>` means “greater than.” Out-of-range integers receive a range message and do not use a guess. In-range incorrect guesses receive high-or-low feedback. A correct guess matches none of these branches; the loop condition handles it next.

## Deciding whether to keep guessing

```csharp
} while (userInput != secretNumber && guessCount < 3);
```

The closing brace ends the inner loop body. `!=` means “is different from.” The loop repeats only while the guess differs from the secret number **and** fewer than three valid guesses have been made. A correct guess or a third valid guess ends the guessing loop.

## Reporting the result

```csharp
if (userInput == secretNumber)
{
    Console.WriteLine(
        $"Your guess number matches the secret number {secretNumber}! You've made {guessCount} guesses"
    );
}
else
{
    Console.WriteLine($"You ran out of guesses. The secret number is {secretNumber}.");
}
```

If the last guess matches the secret number, the program prints a winning message with the number and the count. Otherwise, the player has used all three valid guesses, and the program reveals the secret number. Braces within the interpolated strings insert the variables' values.

## Playing again and ending

```csharp
Console.WriteLine("Type 'y' to play again or type 'n' to quit the game");

playAgain = Console.ReadLine() ?? "Unknown input. Please type in either 'y' or 'n'";
} while (playAgain == "y");

Console.WriteLine("Thanks for playing. Goodbye!");
```

The program reads the replay answer into `playAgain`. `??` uses the text on its right only if `ReadLine()` returns `null`; that fallback is stored, not printed. The outer loop repeats only if the answer is exactly lowercase `y`. Any other answer, including `n`, uppercase `Y`, an empty answer, or `null`, ends the game without another prompt. On replay, the program chooses a new secret number and resets the guess count. After the outer loop ends, it prints the goodbye message.

## Walking through one game

Suppose the random secret number is 42:

1. The player types `hello`. Conversion fails; it does not count as a guess.
2. The player types `101`. It is an integer but outside the range, so it does not count either.
3. The player types `20`, then `60`. Both count; the program says the first is too low and the second is too high.
4. The program warns that one guess remains. The player types `42`, which counts as the third guess and ends the loop with a win.
5. The program reports the answer and three guesses, then asks whether to play again. Entering `y` starts another game; entering `n` ends the program.

If the third valid guess had been wrong, the program would instead report that the player ran out of guesses and reveal 42.

## Current behavior when input ends

If the input stream ends during guessing, `ReadLine()` returns `null`. `TryParse` fails, and the loop asks again without increasing the count. The current code has no exit condition for this situation, so it can repeatedly print prompts and errors. If input ends at the replay prompt instead, the fallback value is stored and the program exits.
