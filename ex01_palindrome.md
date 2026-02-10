#   STEP 1 

PSEUDOCODE 

``` Python

FUNCTION is_palindrome(input_string):
    1. Convert the string to lowercase (for case-insensitivity)
    2. Remove spaces and punctuation
    3. Initialize two pointers: left = 0, right = length - 1
    4. WHILE left < right:
          IF character at left != character at right:
              RETURN False
          Increment left, decrement right
    5. RETURN True



-   PYTHON IMPLEMENTATION:

import string  # to handle punctuation

def is_palindrome(s):
    """
    Check if a string is a palindrome.
    Ignores spaces, punctuation, and capitalization.
    """
    # Normalize string: lowercase, remove spaces and punctuation
    s = ''.join(char for char in s if char in string.ascii_letters + string.digits)
   
    # Initialize pointers
    left = 0
    right = len(s) - 1
   
    # Compare characters from both ends
    while left < right:
        if s[left] != s[right]:
            return False
        left += 1
        right -= 1
   
    return True



-   Test results

# Test cases
examples = ["racecar", "hello", "A man a plan a canal Panama"]

for word in examples:
    result = is_palindrome(word)
    print(f"'{word}' -> {result}")






STEP 3 - REFLECTION

-   What did you learn from solving it before asking AI?

    I learnt some basic concepts in Python, as well as the fundamentals and the syntax that python uses. I also got to understand how functions really work in python and how to use them for various tasks when solving my coding problems.

-   How is your understanding different now?

    I would be sincere to say i was kind of scared of python at first but trying  to solve the palindrome function myself, I am more confident of myself and in trying out new problems and I am willing to explore more problems in python.  


-   Could you now write similar functions (e.g., reverse a string) without help?

    Having to face a similar chalenge to the palindrome function, i could try my best to solve it myself. Even though I may not be able to completely solve the problem, i really won't depend completely on AI.

